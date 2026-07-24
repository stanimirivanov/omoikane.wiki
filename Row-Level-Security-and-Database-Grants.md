<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Row Level Security and Database Grants</h1><h2>1. Purpose</h2><p>This document defines the Stage 1 authorization model for Chat Hub at the PostgreSQL and Supabase boundary.</p><p>It specifies:</p><ul><li><p>database roles;</p></li><li><p>schema privileges;</p></li><li><p>table grants;</p></li><li><p>function execution grants;</p></li><li><p>Row Level Security enablement;</p></li><li><p>read policies;</p></li><li><p>anonymous-user behavior;</p></li><li><p>authenticated-user behavior;</p></li><li><p>service-role behavior;</p></li><li><p>Realtime authorization implications;</p></li><li><p>policy and privilege tests.</p></li></ul><p>This document builds on:</p><ul><li><p>the Stage 1 domain decisions;</p></li><li><p>the PostgreSQL schema specification;</p></li><li><p>the database command and immutability specification.</p></li></ul><p>The central rule is:</p><blockquote><p>Row Level Security governs which persisted rows a caller may read, while explicit database functions govern how persisted state may change.</p></blockquote><hr><h1>2. Authorization Model Summary</h1><p>Stage 1 uses the following separation:</p><pre><code class="language-text">Reads
    ↓
Direct SELECT
    ↓
Table grants
    ↓
Row Level Security

Writes
    ↓
Supabase RPC
    ↓
Explicit PostgreSQL command functions
    ↓
Security-definer authorization checks
</code></pre><p>Ordinary application clients do not receive direct write privileges on:</p><pre><code class="language-text">public.profiles
public.rooms
public.messages
</code></pre><p>This means:</p><ul><li><p>RLS primarily governs direct reads;</p></li><li><p>database functions govern writes;</p></li><li><p>table constraints and triggers remain the final consistency boundary.</p></li></ul><hr><h1>3. Relevant Database Roles</h1><h2>3.1 <code inline="">anon</code></h2><p>The <code inline="">anon</code> role represents requests without an authenticated Supabase user session.</p><p>Stage 1 anonymous users must not access application data.</p><p>The <code inline="">anon</code> role must not be able to:</p><ul><li><p>read profiles;</p></li><li><p>read rooms;</p></li><li><p>read messages;</p></li><li><p>execute application mutation functions;</p></li><li><p>insert, update, or delete application rows.</p></li></ul><hr><h2>3.2 <code inline="">authenticated</code></h2><p>The <code inline="">authenticated</code> role represents requests carrying a valid authenticated Supabase session.</p><p>Authenticated users may:</p><ul><li><p>read permitted profile data;</p></li><li><p>read rooms;</p></li><li><p>read messages;</p></li><li><p>execute approved mutation functions.</p></li></ul><p>Authenticated users must not receive general direct write privileges on application tables.</p><hr><h2>3.3 <code inline="">service_role</code></h2><p>The Supabase service role is a trusted server-side role.</p><p>It:</p><ul><li><p>bypasses Row Level Security;</p></li><li><p>must never be exposed to the browser;</p></li><li><p>may perform administrative and backend operations;</p></li><li><p>is not used by ordinary Angular client code.</p></li></ul><p>The existence of the service role does not weaken the application RLS model because possession of its credentials is restricted to trusted backend environments.</p><hr><h2>3.4 Database owner and migration roles</h2><p>The database owner or migration role may:</p><ul><li><p>create and alter schemas;</p></li><li><p>create tables;</p></li><li><p>create policies;</p></li><li><p>create functions;</p></li><li><p>create triggers;</p></li><li><p>grant privileges;</p></li><li><p>run controlled maintenance operations.</p></li></ul><p>These roles are operational roles and must not be used by the browser application.</p><hr><h2>3.5 Function owner</h2><p>Security-definer command functions should ideally be owned by a dedicated non-login role.</p><p>Conceptually:</p><pre><code class="language-text">chat_hub_api_owner
</code></pre><p>This role should have only the privileges necessary to:</p><ul><li><p>read application rows needed for validation;</p></li><li><p>insert and update application rows through command functions;</p></li><li><p>execute required trusted helper functions.</p></li></ul><p>It should not have unrestricted cluster-level privileges.</p><hr><h1>4. Schema Privileges</h1><h2>4.1 <code inline="">public</code> schema usage</h2><p>The <code inline="">authenticated</code> role requires:</p><pre><code class="language-sql">USAGE ON SCHEMA public
</code></pre><p>This allows access to permitted objects inside the schema.</p><p><code inline="">USAGE</code> does not by itself grant access to tables or functions.</p><hr><h2>4.2 Anonymous schema usage</h2><p>Supabase may already grant <code inline="">USAGE</code> on <code inline="">public</code> to <code inline="">anon</code>.</p><p>Even where schema usage exists, object-level grants and RLS must ensure that anonymous users cannot access Stage 1 application data.</p><p>The design must not rely on schema access denial as the only authorization boundary.</p><hr><h2>4.3 Object creation</h2><p>Neither <code inline="">anon</code> nor <code inline="">authenticated</code> may create objects in <code inline="">public</code>.</p><p>They must not receive:</p><pre><code class="language-sql">CREATE ON SCHEMA public
</code></pre><hr><h1>5. Table Grants</h1><h2>5.1 Grant strategy</h2><p>The authenticated application role receives direct read access only.</p><p>Recommended table grants:</p><pre><code class="language-text">authenticated:
    SELECT ON public.profiles
    SELECT ON public.rooms
    SELECT ON public.messages
</code></pre><p>Recommended direct write restrictions:</p><pre><code class="language-text">authenticated:
    no INSERT
    no UPDATE
    no DELETE
    no TRUNCATE
</code></pre><p>The <code inline="">anon</code> role receives no table access.</p><hr><h2>5.2 <code inline="">public.profiles</code></h2><h3><code inline="">anon</code></h3><pre><code class="language-text">SELECT: denied
INSERT: denied
UPDATE: denied
DELETE: denied
</code></pre><h3><code inline="">authenticated</code></h3><pre><code class="language-text">SELECT: granted, restricted by RLS
INSERT: denied
UPDATE: denied
DELETE: denied
</code></pre><p>Profile creation occurs only through the Auth-user provisioning trigger.</p><p>Profile updates occur only through:</p><pre><code class="language-text">public.update_own_profile(...)
</code></pre><hr><h2>5.3 <code inline="">public.rooms</code></h2><h3><code inline="">anon</code></h3><pre><code class="language-text">SELECT: denied
INSERT: denied
UPDATE: denied
DELETE: denied
</code></pre><h3><code inline="">authenticated</code></h3><pre><code class="language-text">SELECT: granted, restricted by RLS
INSERT: denied
UPDATE: denied
DELETE: denied
</code></pre><p>Room mutations occur only through:</p><pre><code class="language-text">public.create_room(...)
public.update_room(...)
public.archive_room(...)
</code></pre><hr><h2>5.4 <code inline="">public.messages</code></h2><h3><code inline="">anon</code></h3><pre><code class="language-text">SELECT: denied
INSERT: denied
UPDATE: denied
DELETE: denied
</code></pre><h3><code inline="">authenticated</code></h3><pre><code class="language-text">SELECT: granted, restricted by RLS
INSERT: denied
UPDATE: denied
DELETE: denied
</code></pre><p>Message mutations occur only through:</p><pre><code class="language-text">public.create_message(...)
public.edit_message(...)
public.delete_message(...)
</code></pre><hr><h2>5.5 Default privileges</h2><p>Migrations should configure default privileges so newly created tables do not accidentally inherit broad access.</p><p>The intended default is:</p><pre><code class="language-text">No direct table privileges for PUBLIC
No direct write privileges for anon
No direct write privileges for authenticated
</code></pre><p>Default privileges should be set for the role that creates application objects.</p><p>Without this, a future migration may unintentionally expose a new table.</p><hr><h1>6. Function Execution Grants</h1><h2>6.1 Revoke from <code inline="">PUBLIC</code></h2><p>PostgreSQL functions may be executable by <code inline="">PUBLIC</code> unless privileges are explicitly changed.</p><p>Every application command function must therefore have execution revoked from <code inline="">PUBLIC</code>.</p><p>Conceptually:</p><pre><code class="language-sql">REVOKE EXECUTE ON FUNCTION ... FROM PUBLIC;
</code></pre><hr><h2>6.2 Grant to <code inline="">authenticated</code></h2><p>The following functions should be executable only by authenticated users:</p><pre><code class="language-text">update_own_profile

create_room
update_room
archive_room

create_message
edit_message
delete_message
</code></pre><p>Conceptually:</p><pre><code class="language-sql">GRANT EXECUTE ON FUNCTION ... TO authenticated;
</code></pre><hr><h2>6.3 Deny to <code inline="">anon</code></h2><p>The <code inline="">anon</code> role must not receive execution privileges for application commands.</p><p>Even though each function checks <code inline="">auth.uid()</code>, lack of execution privilege provides an earlier and clearer boundary.</p><hr><h2>6.4 Trigger functions</h2><p>Trigger functions must not be directly executable by:</p><pre><code class="language-text">anon
authenticated
PUBLIC
</code></pre><p>This applies to:</p><ul><li><p>Auth-user profile provisioning;</p></li><li><p>immutability triggers;</p></li><li><p>physical-delete prevention triggers.</p></li></ul><p>They exist only as trigger implementation details.</p><hr><h2>6.5 Helper functions</h2><p>Private helper functions should preferably live in a non-exposed schema, such as:</p><pre><code class="language-text">private
</code></pre><p>or another dedicated internal schema.</p><p>Examples may include:</p><pre><code class="language-text">private.require_authenticated_user()
private.normalize_optional_text(...)
private.raise_domain_error(...)
</code></pre><p>If helper functions remain in <code inline="">public</code>, execution must be revoked from application roles unless direct client execution is explicitly intended.</p><hr><h1>7. Row Level Security Enablement</h1><h2>7.1 Required tables</h2><p>RLS must be enabled on:</p><pre><code class="language-text">public.profiles
public.rooms
public.messages
</code></pre><p>Conceptually:</p><pre><code class="language-sql">ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.rooms ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.messages ENABLE ROW LEVEL SECURITY;
</code></pre><hr><h2>7.2 RLS must not be optional</h2><p>A table is not considered complete until:</p><ul><li><p>RLS is enabled;</p></li><li><p>grants are explicit;</p></li><li><p>policies are defined;</p></li><li><p>anonymous and authenticated behavior is tested.</p></li></ul><p>Creating a table first and planning to add RLS later creates an unnecessary exposure window.</p><p>Schema creation and policy creation should occur in the same controlled migration sequence.</p><hr><h2>7.3 Forced RLS</h2><p>PostgreSQL supports:</p><pre><code class="language-sql">FORCE ROW LEVEL SECURITY
</code></pre><p>This causes the table owner to be subject to RLS in most ordinary access paths.</p><h3>Recommended Stage 1 decision</h3><p>Use:</p><pre><code class="language-text">ENABLE ROW LEVEL SECURITY
</code></pre><p>but do not initially use:</p><pre><code class="language-text">FORCE ROW LEVEL SECURITY
</code></pre><h3>Rationale</h3><ul><li><p>command functions use security-definer execution;</p></li><li><p>command authorization is explicitly implemented inside functions;</p></li><li><p>forcing RLS can complicate trusted command behavior;</p></li><li><p>the main threat boundary is application roles, not table ownership;</p></li><li><p>integration tests can still validate application-role behavior directly.</p></li></ul><p>This decision should be revisited if:</p><ul><li><p>command functions are changed to security-invoker;</p></li><li><p>table ownership changes;</p></li><li><p>additional trusted roles are introduced;</p></li><li><p>the authorization model becomes more complex.</p></li></ul><hr><h1>8. Policy Design Principles</h1><h2>8.1 Policies should be explicit</h2><p>Each policy should have:</p><ul><li><p>one table;</p></li><li><p>one operation;</p></li><li><p>one clear purpose;</p></li><li><p>one descriptive name.</p></li></ul><p>Avoid generic names such as:</p><pre><code class="language-text">allow_access
authenticated_policy
user_policy
</code></pre><p>Prefer names such as:</p><pre><code class="language-text">profiles_authenticated_select
rooms_authenticated_select
messages_authenticated_select
</code></pre><hr><h2>8.2 Policies must match actual grants</h2><p>RLS policies do not grant table privileges.</p><p>For a direct <code inline="">SELECT</code> to work, both are required:</p><ol><li><p>the role has <code inline="">SELECT</code>;</p></li><li><p>an RLS policy permits the row.</p></li></ol><p>Similarly, a permissive write policy is irrelevant when the role has no direct write grant.</p><p>This project intentionally uses both layers.</p><hr><h2>8.3 No anonymous policies</h2><p>Stage 1 creates no RLS policy for the <code inline="">anon</code> role.</p><p>Without a matching policy, anonymous row access is denied.</p><p>The absence of an anonymous policy is intentional.</p><hr><h2>8.4 Authenticated-public semantics</h2><p>Stage 1 rooms are public only within the authenticated application.</p><p>Therefore, every authenticated user may read:</p><ul><li><p>every application profile;</p></li><li><p>every room;</p></li><li><p>every message.</p></li></ul><p>This is intentionally simple.</p><p>Later stages may replace these policies with workspace or membership-aware policies.</p><hr><h1>9. Profile Read Policy</h1><h2>9.1 Purpose</h2><p>Authenticated users need profile information to display:</p><ul><li><p>message authors;</p></li><li><p>room creators;</p></li><li><p>presence participants;</p></li><li><p>user-facing names and avatars.</p></li></ul><hr><h2>9.2 Policy behavior</h2><p>Authenticated users may read all rows in:</p><pre><code class="language-text">public.profiles
</code></pre><p>Recommended policy name:</p><pre><code class="language-text">profiles_authenticated_select
</code></pre><p>Conceptual condition:</p><pre><code class="language-sql">TO authenticated
USING (true)
</code></pre><hr><h2>9.3 Exposed fields</h2><p>The current table contains only application-safe fields:</p><pre><code class="language-text">id
display_name
avatar_url
status
created_at
updated_at
</code></pre><p>It does not contain:</p><ul><li><p>email;</p></li><li><p>password;</p></li><li><p>phone number;</p></li><li><p>authentication metadata;</p></li><li><p>session data.</p></li></ul><p>Therefore, table-level authenticated read access is acceptable for Stage 1.</p><hr><h2>9.4 Future projection option</h2><p>If profiles later contain private fields, broad table reads should be replaced by:</p><ul><li><p>a safe view;</p></li><li><p>a dedicated projection table;</p></li><li><p>column-level privileges;</p></li><li><p>or an API function returning only public profile data.</p></li></ul><p>Stage 1 intentionally avoids adding private profile fields.</p><hr><h1>10. Room Read Policy</h1><h2>10.1 Purpose</h2><p>Authenticated users must be able to:</p><ul><li><p>list active rooms;</p></li><li><p>open a room;</p></li><li><p>read archived rooms when referenced or explicitly requested;</p></li><li><p>inspect room metadata.</p></li></ul><hr><h2>10.2 Policy behavior</h2><p>Authenticated users may read all rows in:</p><pre><code class="language-text">public.rooms
</code></pre><p>Recommended policy name:</p><pre><code class="language-text">rooms_authenticated_select
</code></pre><p>Conceptual condition:</p><pre><code class="language-sql">TO authenticated
USING (true)
</code></pre><hr><h2>10.3 Active versus archived rooms</h2><p>RLS does not hide archived rooms.</p><p>Archival is a lifecycle state, not an authorization state.</p><p>The default room-list query filters:</p><pre><code class="language-sql">archived_at IS NULL
</code></pre><p>Archived rooms remain readable for history and direct navigation.</p><hr><h2>10.4 Why archival is not encoded in RLS</h2><p>Using RLS to hide archived rooms would incorrectly treat lifecycle as access control.</p><p>The application needs to read archived rooms in order to:</p><ul><li><p>show historical messages;</p></li><li><p>display room metadata;</p></li><li><p>explain why new activity is disabled;</p></li><li><p>preserve stable references.</p></li></ul><p>Therefore:</p><pre><code class="language-text">Authorization:
authenticated users may read the room

Query behavior:
default navigation excludes archived rooms
</code></pre><hr><h1>11. Message Read Policy</h1><h2>11.1 Purpose</h2><p>Authenticated users must be able to read messages in all Stage 1 rooms.</p><p>Because all rooms are authenticated-public, no membership check is required.</p><hr><h2>11.2 Policy behavior</h2><p>Authenticated users may read all rows in:</p><pre><code class="language-text">public.messages
</code></pre><p>Recommended policy name:</p><pre><code class="language-text">messages_authenticated_select
</code></pre><p>Conceptual condition:</p><pre><code class="language-sql">TO authenticated
USING (true)
</code></pre><hr><h2>11.3 Deleted messages</h2><p>Deleted messages remain readable as rows.</p><p>Their body has already been cleared by the database.</p><p>A deleted message exposes only:</p><ul><li><p>stable identifier;</p></li><li><p>room identifier;</p></li><li><p>author identifier;</p></li><li><p>creation timestamp;</p></li><li><p>optional edit timestamp;</p></li><li><p>deletion timestamp;</p></li><li><p>empty body representation.</p></li></ul><p>This allows conversation chronology to remain intact without exposing deleted content.</p><hr><h2>11.4 Why no author-only read restriction exists</h2><p>Messages are room content, not private author records.</p><p>Restricting message reads to authors would make shared conversation impossible.</p><p>The authorization boundary is the authenticated application itself.</p><hr><h1>12. Write Policies</h1><h2>12.1 No application write policies required initially</h2><p>Because <code inline="">authenticated</code> has no direct:</p><pre><code class="language-text">INSERT
UPDATE
DELETE
</code></pre><p>privileges, application clients cannot mutate tables directly.</p><p>Therefore, Stage 1 does not need permissive application write policies for:</p><pre><code class="language-text">profiles
rooms
messages
</code></pre><p>This keeps the policy surface small.</p><hr><h2>12.2 Optional explicit deny policies</h2><p>PostgreSQL RLS is deny-by-default when no matching policy exists.</p><p>Explicit deny policies are therefore unnecessary.</p><p>Creating policies such as:</p><pre><code class="language-sql">USING (false)
WITH CHECK (false)
</code></pre><p>would add noise without improving security.</p><p>The recommended design is:</p><ul><li><p>no write grants;</p></li><li><p>no write policies;</p></li><li><p>explicit command functions only.</p></li></ul><hr><h2>12.3 Future direct writes</h2><p>If direct client writes are introduced later, they require a new architectural decision.</p><p>The change must define:</p><ul><li><p>exact table privileges;</p></li><li><p>operation-specific policies;</p></li><li><p>column-level grants;</p></li><li><p>immutable-field protection;</p></li><li><p>lifecycle enforcement;</p></li><li><p>tests proving equivalent security to command functions.</p></li></ul><p>Direct writes must not be introduced merely for convenience.</p><hr><h1>13. Command Functions and RLS</h1><h2>13.1 Security-definer commands</h2><p>The command functions use:</p><pre><code class="language-sql">SECURITY DEFINER
</code></pre><p>They execute with the function owner's privileges.</p><p>They must not assume that caller RLS automatically enforces domain authorization.</p><p>Each function must explicitly check:</p><ul><li><p>authenticated actor;</p></li><li><p>row ownership;</p></li><li><p>room state;</p></li><li><p>message state;</p></li><li><p>lifecycle conditions.</p></li></ul><hr><h2>13.2 Caller identity remains available</h2><p>Even inside a security-definer function, the caller's Supabase identity is obtained through:</p><pre><code class="language-sql">auth.uid()
</code></pre><p>The function must derive the actor at execution time.</p><p>The function must never derive ownership from:</p><ul><li><p>a caller-provided UUID;</p></li><li><p>session metadata passed as function arguments;</p></li><li><p>profile display name;</p></li><li><p>email address.</p></li></ul><hr><h2>13.3 Function result visibility</h2><p>A security-definer function may return a row that the caller could not otherwise select.</p><p>Stage 1 command functions must return only rows that are already readable under the authenticated read model.</p><p>Examples:</p><ul><li><p>users may read their updated profile;</p></li><li><p>users may read created rooms;</p></li><li><p>users may read created or edited messages.</p></li></ul><p>This avoids introducing a hidden data-disclosure path through RPC results.</p><hr><h2>13.4 Function qualification</h2><p>Every command function must reference tables and functions with schema-qualified names.</p><p>Example:</p><pre><code class="language-sql">UPDATE public.messages
SET ...
WHERE ...
RETURNING public.messages.*;
</code></pre><p>This protects security-definer execution from malicious object shadowing.</p><hr><h1>14. Realtime and RLS</h1><h2>14.1 Realtime authorization boundary</h2><p>Supabase Realtime database-change delivery must respect the subscriber's authorization to read the changed row.</p><p>For Stage 1:</p><ul><li><p>anonymous subscribers must not receive profile, room, or message changes;</p></li><li><p>authenticated subscribers may receive message changes they are allowed to read;</p></li><li><p>all authenticated users may read all Stage 1 messages.</p></li></ul><hr><h2>14.2 Realtime tables</h2><p>Stage 1 persisted Realtime should initially be enabled for:</p><pre><code class="language-text">public.messages
</code></pre><p>Required events:</p><pre><code class="language-text">INSERT
UPDATE
</code></pre><p>These cover:</p><ul><li><p>message creation;</p></li><li><p>message editing;</p></li><li><p>message soft deletion.</p></li></ul><hr><h2>14.3 Room Realtime</h2><p>Realtime publication for:</p><pre><code class="language-text">public.rooms
</code></pre><p>is deferred.</p><p>Clients may update local room state from command results or reload explicitly.</p><hr><h2>14.4 Profile Realtime</h2><p>Realtime publication for:</p><pre><code class="language-text">public.profiles
</code></pre><p>is not required for the initial Stage 1 implementation.</p><p>Profile changes may be refreshed through normal queries.</p><p>If profile Realtime is later enabled, the same authenticated read policy applies.</p><hr><h2>14.5 Deleted message events</h2><p>Soft deletion produces an <code inline="">UPDATE</code> event.</p><p>The new row contains:</p><pre><code class="language-text">body = ''
deleted_at = timestamp
</code></pre><p>The client must replace any previous active-message state with a deleted-message representation.</p><p>The client must not retain the previous message body after processing the event.</p><hr><h2>14.6 Subscription reconnection</h2><p>Realtime must not be treated as a durable event log.</p><p>After reconnection, the client should:</p><ul><li><p>reload persisted room state as needed;</p></li><li><p>reload the active message window;</p></li><li><p>deduplicate messages by identifier;</p></li><li><p>rebuild presence separately;</p></li><li><p>discard stale typing state.</p></li></ul><p>RLS applies to the fresh database queries as well as the Realtime stream.</p><hr><h1>15. Presence and Broadcast Authorization</h1><h2>15.1 Not governed by table RLS</h2><p>Supabase Presence and Broadcast are not rows in:</p><pre><code class="language-text">profiles
rooms
messages
</code></pre><p>They therefore require Realtime channel authorization rather than table RLS alone.</p><hr><h2>15.2 Authenticated access only</h2><p>Only authenticated users may:</p><ul><li><p>join room presence;</p></li><li><p>publish typing events;</p></li><li><p>receive typing events.</p></li></ul><p>Anonymous participation is prohibited.</p><hr><h2>15.3 Room channel convention</h2><p>Recommended channel identifier:</p><pre><code class="language-text">room:&lt;room-id&gt;
</code></pre><p>The authorization rule is simple in Stage 1:</p><pre><code class="language-text">authenticated user
AND room exists
</code></pre><p>Because all Stage 1 rooms are authenticated-public, no membership lookup is necessary.</p><hr><h2>15.4 Archived rooms</h2><p>Archived rooms are readable but not active collaboration spaces.</p><p>Recommended behavior:</p><ul><li><p>persisted message history remains queryable;</p></li><li><p>no presence tracking;</p></li><li><p>no typing broadcast;</p></li><li><p>no new-message broadcast initiated by commands because creation is prohibited.</p></li></ul><p>Channel authorization or client behavior must prevent normal collaboration state from remaining active for archived rooms.</p><hr><h1>16. Service Role Behavior</h1><h2>16.1 RLS bypass</h2><p>The service role bypasses RLS and can access all rows.</p><p>This is expected and necessary for trusted server-side operations.</p><hr><h2>16.2 Browser prohibition</h2><p>The service-role key must never be:</p><ul><li><p>embedded in Angular source;</p></li><li><p>exposed in client environment variables;</p></li><li><p>returned by Edge Functions;</p></li><li><p>logged to the browser console;</p></li><li><p>committed to version control.</p></li></ul><p>Angular uses only the public Supabase client credentials and the user's session.</p><hr><h2>16.3 Appropriate uses</h2><p>Potential trusted uses include:</p><ul><li><p>administrative repair;</p></li><li><p>controlled data migration;</p></li><li><p>account-lifecycle workflows;</p></li><li><p>backend-only automation;</p></li><li><p>test fixture setup;</p></li><li><p>future moderation tools.</p></li></ul><p>Ordinary user commands should still use the authenticated function surface rather than the service role.</p><hr><h2>16.4 Edge Functions</h2><p>An Edge Function may use:</p><ul><li><p>the caller's authenticated context; or</p></li><li><p>the service role for trusted backend operations.</p></li></ul><p>Using the service role means the Edge Function itself becomes responsible for authorization.</p><p>The service role must not be used merely to avoid designing proper RLS or command checks.</p><hr><h1>17. Administrative Access</h1><h2>17.1 No Stage 1 application administrator role</h2><p>Stage 1 does not define application-level administrators.</p><p>There is no:</p><pre><code class="language-text">admin role
moderator role
room manager role
workspace owner role
</code></pre><p>Only domain ownership exists:</p><ul><li><p>profile owner;</p></li><li><p>room creator;</p></li><li><p>message author.</p></li></ul><hr><h2>17.2 Database administration is operational</h2><p>Database owners and service-role processes are infrastructure-level actors.</p><p>Their capabilities must not be represented as normal application permissions.</p><p>For example:</p><pre><code class="language-text">A database operator can repair a row
</code></pre><p>does not imply:</p><pre><code class="language-text">A Chat Hub user can moderate messages
</code></pre><hr><h1>18. Policy Naming</h1><p>Recommended policy names:</p><pre><code class="language-text">profiles_authenticated_select
rooms_authenticated_select
messages_authenticated_select
</code></pre><p>If policies later become more specific, names should describe their actual rule.</p><p>Examples:</p><pre><code class="language-text">rooms_workspace_members_select
messages_room_members_select
profiles_workspace_members_select
</code></pre><p>Policy names should remain stable enough to support migration reviews and tests.</p><hr><h1>19. Grant Summary</h1><h2>19.1 <code inline="">anon</code></h2>
Object | Privilege
-- | --
public.profiles | None
public.rooms | None
public.messages | None
Application command functions | None
Trigger functions | None

<hr><h1>36. Acceptance Criteria</h1><p>This specification is accepted when the following are agreed:</p><ul><li><p><code inline="">anon</code> cannot read or mutate application data;</p></li><li><p><code inline="">authenticated</code> may directly select all three application tables;</p></li><li><p><code inline="">authenticated</code> has no direct table-write privileges;</p></li><li><p>all application writes use explicit database functions;</p></li><li><p>command functions are executable only by <code inline="">authenticated</code>;</p></li><li><p>execution is revoked from <code inline="">PUBLIC</code>;</p></li><li><p>trigger functions are not client-executable;</p></li><li><p>RLS is enabled on all application tables;</p></li><li><p>authenticated users may read all profiles, rooms, and messages;</p></li><li><p>archived rooms remain readable;</p></li><li><p>deleted messages remain readable with cleared bodies;</p></li><li><p>no Stage 1 write policies are required for application roles;</p></li><li><p>command functions explicitly enforce actor and ownership rules;</p></li><li><p>the service role is restricted to trusted backend use;</p></li><li><p>Realtime message delivery follows the same read authorization model;</p></li><li><p>anonymous clients cannot receive persisted message events;</p></li><li><p>presence and typing require authentication;</p></li><li><p>policy, grant, and privilege-regression tests are implemented;</p></li><li><p>future tables and functions must define security in the same migration that creates them.</p></li></ul><hr><h1>37. Next Deliverable</h1><p>The next architectural document should be:</p><pre><code class="language-text">Stage 1 Migration Plan and Database Test Strategy
</code></pre><p>It should define:</p><ol><li><p>migration boundaries;</p></li><li><p>migration ordering;</p></li><li><p>schema creation;</p></li><li><p>constraints;</p></li><li><p>indexes;</p></li><li><p>trigger creation;</p></li><li><p>command-function creation;</p></li><li><p>grants;</p></li><li><p>RLS policies;</p></li><li><p>Realtime publication changes;</p></li><li><p>local Supabase setup;</p></li><li><p>seed-data ordering;</p></li><li><p>test-user provisioning;</p></li><li><p>database integration-test structure;</p></li><li><p>RLS test execution;</p></li><li><p>rollback and repair strategy;</p></li><li><p>generated TypeScript types;</p></li><li><p>acceptance criteria for a reproducible database environment.</p></li></ol></body></html><!--EndFragment-->
</body>
</html>