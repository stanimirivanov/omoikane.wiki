<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Database Commands and Immutability Enforcement</h1><h2>1. Purpose</h2><p>This document defines the PostgreSQL command model for Stage 1 of Chat Hub.</p><p>It specifies how persisted state may change and how immutable fields and lifecycle rules are enforced.</p><p>The command model applies to:</p><ul><li><p><code inline="">public.profiles</code>;</p></li><li><p><code inline="">public.rooms</code>;</p></li><li><p><code inline="">public.messages</code>.</p></li></ul><p>The central rule is:</p><blockquote><p>Clients may request domain operations, but they must not perform unrestricted row mutations.</p></blockquote><p>The database is responsible for:</p><ul><li><p>deriving the authenticated actor;</p></li><li><p>protecting ownership fields;</p></li><li><p>generating lifecycle timestamps;</p></li><li><p>validating transitions;</p></li><li><p>preventing invalid updates;</p></li><li><p>applying changes atomically.</p></li></ul><p>This document builds on the Stage 1 PostgreSQL schema specification.</p><hr><h1>2. Command Model Overview</h1><p>Stage 1 mutations are represented by explicit PostgreSQL functions.</p><p>The command surface is:</p><pre><code class="language-text">update_own_profile

create_room
update_room
archive_room

create_message
edit_message
delete_message
</code></pre><p>Profile provisioning is handled separately through an Auth-user trigger.</p><p>The client must not receive generic capabilities such as:</p><pre><code class="language-text">insert arbitrary profile
update arbitrary profile row

insert arbitrary room
update arbitrary room row

insert arbitrary message
update arbitrary message row
delete message row
</code></pre><p>Each command must expose only the inputs that the actor is allowed to choose.</p><hr><h1>3. Mutation Strategy</h1><h2>3.1 Reads and writes use different boundaries</h2><p>Stage 1 uses the following general approach:</p><pre><code class="language-text">Reads:
RLS-protected SELECT queries

Writes:
explicit PostgreSQL functions invoked through Supabase RPC
</code></pre><p>This separation provides:</p><ul><li><p>narrow mutation inputs;</p></li><li><p>centralized domain validation;</p></li><li><p>database-managed identity;</p></li><li><p>database-managed timestamps;</p></li><li><p>atomic lifecycle transitions;</p></li><li><p>stronger immutability;</p></li><li><p>predictable error behavior.</p></li></ul><hr><h2>3.2 Commands do not accept ownership fields</h2><p>The following values must be derived from trusted database context:</p><pre><code class="language-text">current profile ID
room creator
message author
created timestamps
edited timestamps
deleted timestamps
archived timestamps
</code></pre><p>For authenticated commands, the actor is:</p><pre><code class="language-sql">auth.uid()
</code></pre><p>A command must fail when:</p><pre><code class="language-sql">auth.uid() is null
</code></pre><p>The client must never be allowed to provide an alternative actor identifier.</p><hr><h2>3.3 Commands do not accept lifecycle timestamps</h2><p>The client must not provide:</p><pre><code class="language-text">created_at
updated_at
edited_at
deleted_at
archived_at
</code></pre><p>The database assigns these using a single command timestamp.</p><p>Conceptually:</p><pre><code class="language-sql">command_time := now();
</code></pre><p>The same timestamp should be reused for all lifecycle fields modified by one operation.</p><p>For example, room archival sets:</p><pre><code class="language-text">archived_at = command_time
updated_at = command_time
</code></pre><p>This avoids small timestamp inconsistencies inside one operation.</p><hr><h2>3.4 Commands are atomic</h2><p>Each function call executes as one PostgreSQL transaction statement.</p><p>A command must either:</p><ul><li><p>validate and commit the complete transition; or</p></li><li><p>fail without changing state.</p></li></ul><p>For example, soft deletion must not be implemented as two independent client requests:</p><pre><code class="language-text">clear body
set deleted_at
</code></pre><p>It must be one atomic command.</p><hr><h1>4. Security Model</h1><h2>4.1 Preferred function security mode</h2><p>Stage 1 mutation functions should normally use:</p><pre><code class="language-sql">security definer
</code></pre><p>This allows command functions to perform narrowly controlled writes while direct table mutation privileges remain unavailable to ordinary client roles.</p><p>A <code inline="">SECURITY DEFINER</code> function runs with the privileges of its owner, so its implementation must be deliberately constrained.</p><p>Every such function must:</p><ul><li><p>derive the actor from <code inline="">auth.uid()</code>;</p></li><li><p>validate ownership explicitly;</p></li><li><p>expose only permitted arguments;</p></li><li><p>use schema-qualified object names;</p></li><li><p>set a safe <code inline="">search_path</code>;</p></li><li><p>avoid dynamic SQL;</p></li><li><p>avoid accepting table names or column names;</p></li><li><p>return only intended data;</p></li><li><p>be owned by a dedicated non-login role where practical.</p></li></ul><hr><h2>4.2 Safe <code inline="">search_path</code></h2><p>Every <code inline="">SECURITY DEFINER</code> function should define an explicit search path.</p><p>Recommended form:</p><pre><code class="language-sql">set search_path = ''
</code></pre><p>All referenced objects must then be schema-qualified:</p><pre><code class="language-sql">public.profiles
public.rooms
public.messages
auth.uid()
</code></pre><p>An alternative is a tightly controlled path such as:</p><pre><code class="language-sql">set search_path = public, pg_temp
</code></pre><p>The empty search path with fully qualified names is preferable because it minimizes object-resolution ambiguity.</p><hr><h2>4.3 Function execution grants</h2><p>Mutation functions should not be executable by <code inline="">PUBLIC</code>.</p><p>Conceptually:</p><pre><code class="language-sql">revoke execute on function ... from public;
</code></pre><p>Execution should be granted only to the Supabase roles that require the command.</p><p>For authenticated application commands:</p><pre><code class="language-text">authenticated
</code></pre><p>The <code inline="">anon</code> role must not execute Stage 1 mutation functions.</p><p>The Auth-user profile provisioning trigger function is not a client-executable command and should not be granted to application roles.</p><hr><h2>4.4 Table mutation grants</h2><p>Ordinary client roles should not receive unrestricted mutation privileges on application tables.</p><p>Recommended baseline:</p>
Table | anon | authenticated
-- | -- | --
profiles | No access | SELECT only
rooms | No access | SELECT only
messages | No access | SELECT only

<hr><h1>25. Acceptance Criteria</h1><p>This command specification is accepted when the following are agreed:</p><ul><li><p>all client mutations use explicit PostgreSQL functions;</p></li><li><p>ordinary application roles have no direct table-write privileges;</p></li><li><p>all command actors come from <code inline="">auth.uid()</code>;</p></li><li><p>ownership fields are absent from client command inputs;</p></li><li><p>lifecycle timestamps are generated by PostgreSQL;</p></li><li><p>functions use a safe explicit <code inline="">search_path</code>;</p></li><li><p>function execution is revoked from <code inline="">PUBLIC</code>;</p></li><li><p>only authenticated users may execute application commands;</p></li><li><p>profile provisioning uses an Auth-user trigger;</p></li><li><p>room archival is terminal;</p></li><li><p>message deletion is terminal;</p></li><li><p>archived rooms reject new messages and message edits;</p></li><li><p>archived rooms permit author soft deletion;</p></li><li><p>no-op metadata and edit commands preserve lifecycle timestamps;</p></li><li><p>constraints remain the final state-consistency boundary;</p></li><li><p>table-specific triggers protect immutable columns;</p></li><li><p>physical deletion is prohibited;</p></li><li><p>row locking is used for lifecycle-sensitive transitions;</p></li><li><p>concurrency tests cover conflicting operations;</p></li><li><p>database integration tests prove both permitted and prohibited behavior.</p></li></ul><hr><h1>26. Next Deliverable</h1><p>The next architectural document should be:</p><pre><code class="language-text">Stage 1 Row Level Security and Database Grants
</code></pre><p>It should define:</p><ol><li><p>database roles involved;</p></li><li><p>schema usage grants;</p></li><li><p>table grants;</p></li><li><p>sequence grants, if any;</p></li><li><p>function execution grants;</p></li><li><p>RLS enablement;</p></li><li><p>forced RLS decision;</p></li><li><p>profile read policies;</p></li><li><p>room read policies;</p></li><li><p>message read policies;</p></li><li><p>behavior for anonymous users;</p></li><li><p>interaction between RLS and Realtime;</p></li><li><p>interaction between RLS and <code inline="">SECURITY DEFINER</code> commands;</p></li><li><p>service-role access;</p></li><li><p>administrative access;</p></li><li><p>policy tests;</p></li><li><p>privilege-regression tests.</p></li></ol><p>After that specification is accepted, the project will be ready to define the migration sequence and executable SQL.</p></body></html><!--EndFragment-->
</body>
</html>