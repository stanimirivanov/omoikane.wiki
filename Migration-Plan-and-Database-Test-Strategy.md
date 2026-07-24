# Migration Plan and Database Test Strategy

## 1. Purpose

This document defines how the Stage 1 Chat Hub database will be implemented, verified, and reproduced.

It translates the approved architecture into an ordered migration plan covering:

* extensions;
* application tables;
* constraints;
* indexes;
* helper functions;
* profile provisioning;
* command functions;
* immutability triggers;
* grants;
* Row Level Security;
* Realtime publication;
* seed data;
* generated TypeScript types;
* database integration tests;
* CI validation.

The objective is to make the database implementation:

* deterministic;
* repeatable;
* testable;
* reviewable;
* secure by default;
* safe to evolve.

This document is the final database-planning document before implementation begins.

---

# 2. Implementation Principles

## 2.1 Migrations are the source of truth

The database schema must be defined entirely through version-controlled migrations.

Manual changes through the Supabase dashboard are not part of the authoritative schema.

The dashboard may be used for inspection, but any persistent database change must be represented in a migration.

---

## 2.2 A fresh database must be reproducible

A new developer or CI environment must be able to produce the complete Stage 1 database by running the migration sequence from an empty local Supabase instance.

The result must include:

* tables;
* constraints;
* indexes;
* functions;
* triggers;
* grants;
* policies;
* Realtime publication configuration.

---

## 2.3 Security is created with the object

A table or function must not be introduced in one migration and secured later.

Every migration that creates a security-sensitive object must also define:

* its owner;
* its privileges;
* its RLS status;
* its policies;
* its execution grants;
* its tests.

This avoids temporary or forgotten exposure.

---

## 2.4 Migrations are forward-only

Production migrations are treated as forward-only.

The preferred recovery model is:

```text
identify defect
    ↓
write corrective migration
    ↓
apply correction
```

Down migrations are not required for ordinary production deployment.

Local development may reset the database and replay all migrations.

---

## 2.5 Tests must run from a clean database

The primary database test suite must start from:

```text
empty local Supabase database
    ↓
apply all migrations
    ↓
create test identities and fixtures
    ↓
run tests
```

Tests must not depend on previously created local state.

---

# 3. Supabase Project Layout

Recommended repository structure:

```text
supabase/
├── config.toml
├── migrations/
│   ├── <timestamp>_create_internal_schema.sql
│   ├── <timestamp>_create_profiles.sql
│   ├── <timestamp>_create_rooms.sql
│   ├── <timestamp>_create_messages.sql
│   ├── <timestamp>_create_profile_provisioning.sql
│   ├── <timestamp>_create_command_functions.sql
│   ├── <timestamp>_create_immutability_triggers.sql
│   ├── <timestamp>_configure_grants_and_rls.sql
│   └── <timestamp>_configure_realtime.sql
├── seed.sql
└── tests/
    ├── helpers/
    ├── schema/
    ├── commands/
    ├── authorization/
    ├── realtime/
    └── concurrency/
```

Exact migration filenames should use the Supabase CLI timestamp convention.

Example:

```text
20260724130000_create_profiles.sql
```

Do not manually renumber migration files after they have been shared or applied.

---

# 4. Migration Boundaries

The initial implementation should use a small number of cohesive migrations.

The recommended sequence is:

1. internal schemas and extensions;
2. profiles;
3. rooms;
4. messages;
5. profile provisioning;
6. command functions;
7. immutability and delete-protection triggers;
8. grants and Row Level Security;
9. Realtime configuration.

Seed data remains outside the production migration chain.

---

# 5. Migration 1: Internal Schemas and Extensions

## 5.1 Purpose

Create internal database namespaces and ensure required PostgreSQL capabilities are available.

---

## 5.2 Internal schema

Create a non-exposed schema for implementation helpers.

Recommended name:

```text
private
```

Purpose:

* helper functions;
* reusable validation;
* domain-error helpers;
* implementation details not intended for direct Data API exposure.

Conceptually:

```sql
create schema if not exists private;
```

---

## 5.3 Schema privileges

Application roles must not receive general access to the internal schema.

Recommended:

```text
anon:
    no usage

authenticated:
    no usage

PUBLIC:
    no usage
```

Trusted function owners and migration roles may use the schema.

---

## 5.4 UUID support

The schema uses:

```sql
gen_random_uuid()
```

The migration must verify that the required functionality is available in the Supabase PostgreSQL environment.

No application-specific UUID extension should be added unless required by the deployed PostgreSQL version.

---

## 5.5 Optional helper functions

Only helpers that eliminate real duplication should be added.

Potential helpers include:

```text
private.current_actor_id()
private.normalize_optional_text(text)
private.raise_domain_error(text)
```

However, helpers should not obscure simple command logic.

For Stage 1, schema-qualified direct use of:

```sql
auth.uid()
btrim(...)
nullif(...)
```

may be clearer than introducing many abstractions.

---

# 6. Migration 2: Profiles

## 6.1 Create `public.profiles`

Create the table with:

```text
id
display_name
avatar_url
status
created_at
updated_at
```

---

## 6.2 Required constraints

Create:

```text
profiles_pkey
profiles_user_fkey
profiles_display_name_not_blank
profiles_display_name_length
profiles_avatar_url_valid_length
profiles_status_valid_length
profiles_timestamps_valid
```

---

## 6.3 Referential behavior

The profile identifier references:

```text
auth.users.id
```

with restrictive update and delete behavior.

---

## 6.4 Indexes

The primary key index is sufficient for Stage 1.

No additional profile index is created.

---

## 6.5 Initial privileges

Immediately revoke broad access.

The table should not remain accessible through default grants while later security migrations are pending.

Recommended initial state:

```text
PUBLIC:
    no privileges

anon:
    no privileges

authenticated:
    no privileges initially
```

Authenticated `SELECT` is granted later in the consolidated authorization migration.

---

# 7. Migration 3: Rooms

## 7.1 Create `public.rooms`

Create the table with:

```text
id
name
normalized_name
description
created_by
created_at
updated_at
archived_at
```

---

## 7.2 Normalized name

Preferred implementation:

```sql
normalized_name text
generated always as (lower(btrim(name))) stored
```

Before committing the migration, verify this expression is accepted by the local Supabase PostgreSQL version.

Fallback implementation:

* ordinary non-null `normalized_name` column;
* value assigned only by command functions;
* consistency check constraint;
* no direct client writes.

The fallback should be used only if the generated-column approach is unsupported.

---

## 7.3 Required constraints

Create:

```text
rooms_pkey
rooms_created_by_fkey
rooms_normalized_name_key
rooms_name_not_blank
rooms_name_length
rooms_description_valid_length
rooms_timestamps_valid
rooms_archive_update_valid
```

---

## 7.4 Required indexes

Create:

```text
rooms_active_normalized_name_id_idx
```

Definition:

```text
(normalized_name, id)
where archived_at is null
```

Do not create a duplicate standalone index on `normalized_name`, because the unique constraint already creates one.

---

## 7.5 Initial privileges

Revoke all broad access immediately.

Authenticated read access is granted in the authorization migration.

---

# 8. Migration 4: Messages

## 8.1 Create `public.messages`

Create the table with:

```text
id
room_id
author_id
body
created_at
edited_at
deleted_at
```

---

## 8.2 Required constraints

Create:

```text
messages_pkey
messages_room_id_fkey
messages_author_id_fkey
messages_state_valid
messages_timestamps_valid
```

---

## 8.3 Message-state invariant

The central state constraint must enforce:

```text
active message:
    deleted_at is null
    body is nonblank
    body length <= 4000

deleted message:
    deleted_at is not null
    body = ''
```

This constraint must exist before command functions are created.

---

## 8.4 Required index

Create:

```text
messages_room_created_id_idx
```

Definition:

```text
(room_id, created_at desc, id desc)
```

This is the primary message-history and pagination index.

---

## 8.5 Initial privileges

Revoke broad access immediately.

Authenticated read access is granted later.

---

# 9. Migration 5: Profile Provisioning

## 9.1 Trigger function

Create the Auth-user provisioning function.

Recommended name:

```text
public.handle_new_auth_user
```

or:

```text
private.handle_new_auth_user
```

Preferred location:

```text
private
```

if the Supabase trigger configuration can reference it cleanly.

---

## 9.2 Security properties

The function must:

* use `SECURITY DEFINER`;
* use a safe `search_path`;
* use schema-qualified references;
* not be executable by application roles;
* perform only profile provisioning.

---

## 9.3 Trigger

Create:

```text
on_auth_user_created
```

on:

```text
auth.users
```

Execution:

```text
AFTER INSERT
FOR EACH ROW
```

---

## 9.4 Display-name fallback

The trigger must derive the initial display name from:

1. valid user metadata;
2. email local part;
3. `New User`.

The value must be trimmed and bounded to 80 characters.

---

## 9.5 Tests required before continuing

Before writing commands, verify:

* Auth signup creates a profile;
* invalid metadata does not violate profile constraints;
* profile creation failure rolls back the Auth insert;
* duplicate profile provisioning fails visibly.

A broken signup trigger blocks all later application testing.

---

# 10. Migration 6: Command Functions

## 10.1 Functions to create

Create:

```text
public.update_own_profile
public.create_room
public.update_room
public.archive_room
public.create_message
public.edit_message
public.delete_message
```

---

## 10.2 Function requirements

Every function must define:

* exact argument types;
* exact return type;
* `SECURITY DEFINER`;
* explicit `search_path`;
* authentication check;
* ownership check where applicable;
* validation;
* row locking where required;
* authoritative timestamps;
* stable domain errors;
* no dynamic SQL.

---

## 10.3 Function creation transaction

Function creation, ownership assignment, execution revocation, and authenticated execution grants should be kept close together.

Prefer:

```text
create function
    ↓
alter function owner
    ↓
revoke execute from public
    ↓
grant execute to authenticated
```

within the same migration.

Do not rely on a later migration to revoke default function execution.

---

## 10.4 Locking conventions

Document and apply one consistent locking strategy.

Recommended:

### Room update and archive

Lock the room row with:

```text
FOR UPDATE
```

### Message edit and delete

Lock the message row before validating terminal state.

Where the room state is also required, use the same lock order consistently.

### Message creation

Serialize appropriately against room archival.

For Stage 1, locking the room row is acceptable.

---

## 10.5 No-op behavior

The following commands should not change lifecycle timestamps when normalized data is unchanged:

```text
update_own_profile
update_room
edit_message
```

The function should return the existing row without issuing a meaningful update.

---

# 11. Migration 7: Immutability and Delete Protection

## 11.1 Trigger functions

Create table-specific protection functions:

```text
private.protect_profile_immutability
private.protect_room_immutability
private.protect_message_immutability
private.prevent_physical_delete
```

---

## 11.2 Profile trigger

Protect:

```text
id
created_at
```

---

## 11.3 Room trigger

Protect:

```text
id
created_by
created_at
```

Also enforce:

* archive cannot be reversed;
* archived room cannot be mutated after archival.

---

## 11.4 Message trigger

Protect:

```text
id
room_id
author_id
created_at
```

Also enforce:

* deletion cannot be reversed;
* deleted row cannot be modified.

---

## 11.5 Physical deletion

Create delete-prevention triggers on:

```text
profiles
rooms
messages
```

Every ordinary physical delete must raise an intentional error.

---

## 11.6 Trigger interaction tests

Verify approved command functions still succeed after triggers are enabled.

A protection trigger that blocks valid commands is a migration defect.

---

# 12. Migration 8: Grants and Row Level Security

## 12.1 Revoke unsafe defaults

Explicitly revoke table privileges from:

```text
PUBLIC
anon
authenticated
```

before applying final grants.

---

## 12.2 Grant schema usage

Grant required schema usage to:

```text
authenticated
```

Do not grant internal-schema usage.

---

## 12.3 Grant authenticated reads

Grant:

```text
SELECT ON public.profiles
SELECT ON public.rooms
SELECT ON public.messages
```

to:

```text
authenticated
```

---

## 12.4 Direct writes remain denied

Do not grant:

```text
INSERT
UPDATE
DELETE
TRUNCATE
```

to application roles.

---

## 12.5 Enable RLS

Enable RLS on all three application tables.

Do not initially force RLS.

---

## 12.6 Create policies

Create:

```text
profiles_authenticated_select
rooms_authenticated_select
messages_authenticated_select
```

Each permits authenticated `SELECT`.

No anonymous policies.

No application write policies.

---

## 12.7 Default privileges

Configure default privileges for the migration/object-owner role so future:

* tables;
* sequences;
* functions;

do not become broadly accessible.

At minimum:

```text
future tables:
    no PUBLIC privileges

future functions:
    no PUBLIC execution
```

Because default privileges are role-specific, the migration must apply them for the role that will create future objects.

---

# 13. Migration 9: Realtime Configuration

## 13.1 Persisted Realtime scope

Add:

```text
public.messages
```

to the Supabase Realtime publication.

Required change events:

```text
INSERT
UPDATE
```

PostgreSQL publication membership is table-based; client subscriptions determine which operation types are handled.

---

## 13.2 Replica identity

Determine whether the default replica identity provides sufficient old and new row information for update handling.

Stage 1 primarily requires the new row after:

* edit;
* soft deletion.

Do not enable broader replica identity unless required.

---

## 13.3 Deferred tables

Do not initially add:

```text
public.profiles
public.rooms
```

to the Realtime publication.

Their state can be reconciled from command results and explicit reads.

---

## 13.4 Migration idempotence

Publication changes must account for local reset and repeated environment provisioning.

The migration should avoid failing unpredictably if the publication already contains the table due to environment defaults.

---

# 14. Seed Data Strategy

## 14.1 Seed data is not production schema

Development data belongs in:

```text
supabase/seed.sql
```

It must not be placed in production migrations.

---

## 14.2 Purpose

Seed data supports:

* local UI development;
* repository testing;
* pagination testing;
* archived-room behavior;
* deleted-message rendering;
* edited-message rendering.

---

## 14.3 Recommended seed dataset

Create:

* 3 to 5 test users;
* matching profiles;
* 3 active rooms;
* 1 archived room;
* 20 to 50 messages;
* at least 2 edited messages;
* at least 2 deleted messages;
* messages with identical timestamps where practical for cursor testing;
* messages authored by multiple users.

---

## 14.4 Auth users

Because profiles are provisioned from `auth.users`, seed creation must account for the Auth schema.

Preferred approaches:

1. create test users using Supabase administrative APIs during test setup;
2. use supported local development seeding patterns;
3. avoid manually inserting incomplete Auth rows unless the local Supabase testing approach explicitly supports it.

The seed process must exercise the provisioning trigger where practical.

---

## 14.5 Deterministic identifiers

Use deterministic UUID values for stable seed fixtures.

Example categories:

```text
user A
user B
room general
room random
archived room
known message IDs
```

This makes tests and local debugging easier.

Do not use deterministic identifiers for production-created application records.

---

# 15. Database Test Layers

The database test suite should be divided into five layers.

## Layer 1: Schema tests

Verify database shape and metadata.

## Layer 2: Constraint and trigger tests

Verify invalid states are rejected.

## Layer 3: Command tests

Verify domain operations and lifecycle transitions.

## Layer 4: Authorization tests

Verify grants, RLS, and actor boundaries.

## Layer 5: Concurrency and Realtime tests

Verify race behavior and event delivery.

---

# 16. Test Environment

## 16.1 Local Supabase

Database tests should run against a local Supabase stack.

Required local services include:

* PostgreSQL;
* Auth;
* Realtime;
* API gateway where RPC behavior is tested.

---

## 16.2 Test isolation

Preferred approach:

```text
reset database once per test suite
    ↓
apply migrations
    ↓
create test users
    ↓
create deterministic fixtures
    ↓
run isolated test transactions or clean fixtures
```

For tests involving:

* concurrent sessions;
* Realtime;
* Auth triggers;

transaction rollback alone may not be sufficient.

Those tests should use explicit fixture setup and cleanup or database resets.

---

## 16.3 Test credentials

Tests should use separate clients for:

```text
anonymous
authenticated user A
authenticated user B
service role
administrative SQL connection
```

Never simulate all actors through one privileged connection.

---

## 16.4 Claims

Authorization tests must execute with realistic Supabase JWT claims or through authenticated Supabase clients.

Setting only the database role without the expected user claims may not accurately exercise:

```sql
auth.uid()
```

---

# 17. Schema Tests

Schema tests must verify:

## Profiles

* table exists;
* expected columns exist;
* types are correct;
* nullability is correct;
* defaults are correct;
* primary key exists;
* Auth foreign key exists;
* expected checks exist.

## Rooms

* table exists;
* generated normalization exists;
* normalized uniqueness exists;
* creator foreign key exists;
* active-room index exists;
* lifecycle constraints exist.

## Messages

* table exists;
* body is non-null;
* room and author foreign keys exist;
* state constraint exists;
* timestamp constraint exists;
* pagination index exists.

---

# 18. Constraint Tests

## 18.1 Profiles

Reject:

* blank display name;
* overlong display name;
* blank non-null avatar;
* overlong avatar;
* blank non-null status;
* overlong status;
* invalid timestamp ordering.

---

## 18.2 Rooms

Reject:

* blank name;
* overlong name;
* duplicate normalized name;
* blank non-null description;
* overlong description;
* invalid creator reference;
* invalid timestamp ordering.

---

## 18.3 Messages

Reject:

* active message with empty body;
* active whitespace-only body;
* active body over 4,000 characters;
* deleted message with retained body;
* empty body without `deleted_at`;
* invalid room reference;
* invalid author reference;
* invalid timestamp ordering.

---

# 19. Trigger Tests

## 19.1 Profile immutability

Reject direct changes to:

```text
id
created_at
```

---

## 19.2 Room immutability

Reject direct changes to:

```text
id
created_by
created_at
```

Reject:

* clearing `archived_at`;
* changing archived room metadata;
* changing archived room timestamps;
* physical deletion.

---

## 19.3 Message immutability

Reject direct changes to:

```text
id
room_id
author_id
created_at
```

Reject:

* clearing `deleted_at`;
* modifying a deleted message;
* restoring deleted body;
* physical deletion.

---

# 20. Command Tests

## 20.1 `update_own_profile`

Verify:

* actor updates own profile;
* actor cannot target another profile;
* normalization works;
* validation works;
* actual change updates timestamp;
* no-op preserves timestamp.

---

## 20.2 `create_room`

Verify:

* actor becomes creator;
* generated ID and timestamps exist;
* room starts active;
* normalized uniqueness is enforced;
* description normalization works.

---

## 20.3 `update_room`

Verify:

* creator can update active room;
* non-creator cannot;
* archived room cannot be changed;
* name conflicts fail;
* no-op preserves timestamp.

---

## 20.4 `archive_room`

Verify:

* creator can archive;
* non-creator cannot;
* repeated archive fails;
* transition is terminal;
* update and archive timestamps are coherent.

---

## 20.5 `create_message`

Verify:

* author derives from actor;
* active room accepts message;
* archived room rejects message;
* body validation works;
* lifecycle fields start in initial state.

---

## 20.6 `edit_message`

Verify:

* author can edit;
* another user cannot;
* archived-room edit fails;
* deleted-message edit fails;
* actual edit sets timestamp;
* no-op preserves timestamp.

---

## 20.7 `delete_message`

Verify:

* author can delete;
* another user cannot;
* body is cleared;
* deletion timestamp is set;
* archived-room deletion succeeds;
* repeated deletion fails;
* prior edit timestamp remains unchanged.

---

# 21. Authorization Tests

## 21.1 Anonymous role

Verify anonymous users cannot:

* read profiles;
* read rooms;
* read messages;
* execute command functions.

---

## 21.2 Authenticated reads

Verify authenticated users can read:

* all profiles;
* active and archived rooms;
* active and deleted messages.

---

## 21.3 Direct writes

Verify authenticated users cannot directly:

* insert;
* update;
* delete;

on any application table.

---

## 21.4 Function execution

Verify:

```text
authenticated:
    can execute application commands

anon:
    cannot execute application commands

PUBLIC:
    cannot execute application commands
```

---

## 21.5 Trigger and helper execution

Verify application roles cannot directly execute:

* trigger functions;
* private helper functions;
* physical-delete protection functions.

---

# 22. Privilege Metadata Tests

Runtime tests alone are insufficient.

The suite must inspect PostgreSQL catalogs to verify:

* RLS is enabled;
* expected policies exist;
* unexpected policies do not exist;
* table privileges match the approved matrix;
* function execution grants match the approved matrix;
* `PUBLIC` has no command execution;
* internal schema access is restricted;
* expected triggers exist;
* function security mode is correct;
* function `search_path` is explicit.

These tests protect against future migration regressions.

---

# 23. Concurrency Tests

Concurrency tests should use separate database connections or Supabase clients.

---

## 23.1 Duplicate room creation

Two users concurrently create:

```text
General
 general
```

Expected:

* one succeeds;
* one receives a room-name conflict;
* one room exists.

---

## 23.2 Conflicting room rename

Two rooms are concurrently renamed to equivalent normalized names.

Expected:

* one succeeds;
* one fails on unique conflict;
* no duplicate normalized name exists.

---

## 23.3 Concurrent room archival

Two archive requests target the same active room.

Expected:

* one succeeds;
* one reports already archived;
* archive timestamp is written once.

---

## 23.4 Message creation versus archival

One transaction creates a message while another archives the room.

Expected final state must be serializable as one valid ordering:

```text
message committed before archival
```

or:

```text
archival committed first and message creation failed
```

Invalid outcome:

```text
message committed after the room was already archived
```

according to database ordering.

---

## 23.5 Edit versus deletion

One request edits while another deletes the same message.

Expected:

* operations serialize;
* deletion remains terminal;
* final state is valid;
* deleted body is empty.

Depending on lock order, either:

```text
edit succeeds, then delete succeeds
```

or:

```text
delete succeeds, edit fails
```

---

## 23.6 Concurrent deletion

Two delete requests target the same message.

Expected:

* one succeeds;
* one reports already deleted;
* one deletion timestamp remains authoritative.

---

# 24. Pagination Tests

Create enough messages to span several pages.

Verify:

* newest page is ordered deterministically;
* older cursor query returns the correct next page;
* no duplicate message appears between pages;
* no message is skipped;
* equal `created_at` values are disambiguated by `id`;
* deleted messages remain in order;
* new messages do not cause offset drift;
* query plan uses the pagination index where practical.

---

# 25. Realtime Tests

## 25.1 Message creation

Authenticated subscriber receives an insert event.

Verify:

* message ID;
* room ID;
* author ID;
* body;
* lifecycle timestamps.

---

## 25.2 Message edit

Subscriber receives an update event.

Verify:

* same message ID;
* updated body;
* `edited_at` populated;
* immutable fields unchanged.

---

## 25.3 Message deletion

Subscriber receives an update event.

Verify:

```text
body = ''
deleted_at is not null
```

The client-side test should ensure previous body content is removed from local state.

---

## 25.4 Anonymous subscription

Anonymous client must not receive persisted message events.

---

## 25.5 Reconnect behavior

After disconnect and reconnect:

* fresh query returns authoritative state;
* missed messages are recovered;
* events are deduplicated by message ID.

---

# 26. Test Data Management

## 26.1 Fixed fixtures

Use known fixture IDs for:

* users;
* rooms;
* messages.

Keep them in one test helper module.

---

## 26.2 Builder functions

Recommended test helpers:

```text
createTestUser
signInTestUser
createRoomAs
createMessageAs
archiveRoomAs
editMessageAs
deleteMessageAs
```

Helpers should call the same RPC surface as the real application unless a test explicitly targets lower-level database behavior.

---

## 26.3 Administrative fixture setup

Administrative setup may use:

* service role;
* direct SQL;
* supported Supabase admin APIs.

Tests must distinguish between:

```text
fixture creation
```

and:

```text
behavior under test
```

An authorization test should not accidentally perform the tested action with the service role.

---

# 27. Test Framework Choice

The exact framework may be selected during implementation.

Acceptable options include:

* PostgreSQL-native tests;
* pgTAP;
* TypeScript integration tests using the Supabase client;
* a combination of SQL metadata tests and TypeScript behavior tests.

Recommended split:

```text
SQL or pgTAP:
    schema
    constraints
    grants
    policies
    triggers

TypeScript integration tests:
    Auth
    RPC commands
    multiple users
    Realtime
    concurrency
```

This combines precise database inspection with realistic application behavior.

---

# 28. CI Pipeline

The database CI job should perform:

1. install required tooling;
2. start local Supabase;
3. reset the database;
4. apply all migrations;
5. execute seed or test fixture setup;
6. run schema tests;
7. run constraint tests;
8. run command tests;
9. run authorization tests;
10. run concurrency tests;
11. run Realtime tests where CI reliability permits;
12. generate TypeScript database types;
13. verify generated types are committed and unchanged;
14. stop local services.

---

# 29. Generated TypeScript Types

## 29.1 Generation point

Generate types only after all schema migrations have been applied.

The generated file should reflect:

* tables;
* columns;
* nullability;
* generated fields;
* function arguments;
* function return types.

---

## 29.2 Suggested location

Recommended:

```text
libs/shared-schema/src/lib/database.types.ts
```

or a more infrastructure-specific location:

```text
libs/supabase-types/src/lib/database.types.ts
```

The second option is architecturally cleaner because generated database types are infrastructure contracts, not shared domain entities.

---

## 29.3 Generated file policy

The generated file should:

* be committed;
* not be manually edited;
* contain a header noting it is generated;
* be regenerated after schema changes;
* be checked in CI for drift.

---

## 29.4 Domain separation

Generated database types must not be used as the complete Angular domain model.

The application should map:

```text
generated database row
    ↓
repository model
    ↓
domain entity or view model
```

This is especially important for:

* deleted messages;
* branded identifiers;
* JavaScript `Date` conversion;
* command-specific input types;
* transient presence and typing state.

---

# 30. Local Development Workflow

Recommended workflow:

```text
supabase start
supabase db reset
run database tests
generate TypeScript types
start Angular application
```

A root script may later expose this as:

```text
db:start
db:reset
db:test
db:types
```

Exact scripts will be defined during implementation.

---

# 31. Migration Review Checklist

Every migration review should verify:

## Structure

* migration has one cohesive purpose;
* object names follow conventions;
* references are schema-qualified.

## Security

* unsafe default grants are revoked;
* RLS is enabled where required;
* function execution is restricted;
* security-definer functions use safe `search_path`;
* no service-role secret is introduced.

## Integrity

* constraints have explicit names;
* referential actions are intentional;
* immutable fields remain protected;
* lifecycle transitions remain terminal.

## Performance

* required query indexes exist;
* duplicate indexes are avoided;
* index order matches query order.

## Testing

* migration has matching tests;
* a clean reset succeeds;
* generated types are updated if necessary.

---

# 32. Repair Strategy

## 32.1 Development

During early local development, an unapplied or unpublished migration may be edited before it becomes part of shared history.

Once shared, it should be treated as immutable.

---

## 32.2 Shared environments

After a migration has been applied to a shared environment:

* do not rewrite it;
* create a corrective migration;
* add a regression test;
* document any data repair.

---

## 32.3 Data repair migrations

A repair migration should clearly separate:

1. schema preparation;
2. data correction;
3. new constraint enforcement.

For example:

```text
add temporary nullable column or relaxed constraint
    ↓
repair existing rows
    ↓
enforce final invariant
```

Stage 1 begins from a new schema, so complex repair migrations should not initially be necessary.

---

# 33. Rollback Philosophy

## 33.1 Local rollback

Use:

```text
database reset
```

and replay all migrations.

---

## 33.2 Production rollback

Do not assume destructive down migrations are safe.

Preferred production response:

* stop affected deployment if necessary;
* restore from backup only for severe data corruption;
* otherwise deploy a corrective migration.

---

## 33.3 Function rollback

A defective function can usually be corrected with:

```text
CREATE OR REPLACE FUNCTION
```

in a new migration.

The new migration must preserve:

* owner;
* security mode;
* search path;
* grants.

---

# 34. Implementation Milestones

## Milestone 1: Local database boots

Complete when:

* Supabase starts locally;
* all migrations apply;
* database reset succeeds.

---

## Milestone 2: Schema integrity passes

Complete when:

* tables exist;
* constraints pass;
* indexes exist;
* generated columns behave correctly.

---

## Milestone 3: Auth provisioning works

Complete when:

* test signup creates a valid profile;
* invalid metadata is handled;
* trigger tests pass.

---

## Milestone 4: Commands work

Complete when:

* all seven commands are implemented;
* valid transitions succeed;
* invalid transitions fail.

---

## Milestone 5: Security passes

Complete when:

* anonymous access is denied;
* authenticated reads succeed;
* direct writes fail;
* function execution grants are correct;
* RLS metadata tests pass.

---

## Milestone 6: Realtime works

Complete when:

* message insert and update events are delivered;
* anonymous subscribers receive nothing;
* deleted messages arrive with cleared bodies.

---

## Milestone 7: Types are generated

Complete when:

* database types are generated;
* committed;
* verified in CI.

At that point, Angular implementation may begin.

---

# 35. Acceptance Criteria

The database implementation is ready for Angular integration when:

* a clean local reset applies every migration successfully;
* only `profiles`, `rooms`, and `messages` exist as Stage 1 application tables;
* profile provisioning works through the Auth trigger;
* all constraints and indexes match the schema specification;
* all command functions match the approved command contracts;
* immutable fields are protected;
* physical deletion is prohibited;
* anonymous access is denied;
* authenticated reads match the approved RLS model;
* authenticated direct writes fail;
* command execution grants are correct;
* message Realtime works for inserts and updates;
* concurrency tests preserve valid final states;
* pagination tests pass;
* generated TypeScript types are current;
* CI can reproduce the environment from an empty database.

---

# 36. Implementation Order

After this document is accepted, implementation should proceed in this order:

```text
1. Initialize local Supabase
2. Create migration files
3. Implement profiles schema
4. Implement rooms schema
5. Implement messages schema
6. Implement profile provisioning
7. Implement command functions
8. Implement immutability triggers
9. Implement grants and RLS
10. Configure Realtime
11. Add seed data
12. Add database tests
13. Generate TypeScript types
14. Validate clean reset and CI
```

Do not start Angular repositories or Signal Stores until the database contract and generated types are stable.

---

# 37. Next Document

Only one architecture document remains before implementation:

```text
Stage 1 Angular Architecture and Repository Contracts
```

It should define:

* Nx library boundaries;
* dependency direction;
* generated database-type location;
* Supabase client ownership;
* repository interfaces;
* domain models;
* command input models;
* error mapping;
* Signal Store boundaries;
* authentication integration;
* Realtime integration;
* presence and typing boundaries;
* vertical-slice implementation order.

After that document, the project should move directly into implementation.
