# Angular Architecture and Repository Contracts

## 1. Purpose

This document defines the Angular and Nx architecture for Stage 1 of Chat Hub.

It translates the approved database design into application boundaries covering:

* Nx project structure;
* library responsibilities;
* dependency direction;
* generated Supabase types;
* domain models;
* repository interfaces;
* command input contracts;
* authentication integration;
* Signal Store boundaries;
* Realtime integration;
* presence and typing;
* error mapping;
* route composition;
* implementation order.

This is the final architecture document before implementation begins.

---

# 2. Architectural Goals

The Angular application should:

* depend on domain contracts rather than Supabase details;
* keep generated database types out of UI code;
* isolate authentication and infrastructure concerns;
* use Signal Stores for feature state;
* avoid global application state where feature-local state is sufficient;
* keep persisted and transient state separate;
* support Realtime without making Realtime the source of truth;
* preserve Nx dependency boundaries;
* allow repositories to be tested independently;
* make future workspace and private-room features possible without a complete rewrite.

The primary application flow is:

```text
Angular component
    ↓
Signal Store
    ↓
Repository interface
    ↓
Supabase repository implementation
    ↓
Supabase client
    ↓
PostgreSQL / Auth / Realtime
```

---

# 3. High-Level Nx Structure

Recommended Stage 1 structure:

```text
apps/
└── client/
    └── src/
        └── app/

libs/
├── auth/
│   ├── domain/
│   ├── data-access/
│   └── feature/
├── profiles/
│   ├── domain/
│   └── data-access/
├── rooms/
│   ├── domain/
│   ├── data-access/
│   ├── feature-list/
│   └── feature-room/
├── messages/
│   ├── domain/
│   ├── data-access/
│   └── feature/
├── realtime/
│   └── data-access/
├── presence/
│   ├── domain/
│   └── data-access/
├── typing/
│   ├── domain/
│   └── data-access/
├── supabase/
│   ├── client/
│   └── generated-types/
├── shared/
│   ├── util/
│   ├── ui/
│   └── testing/
└── app-shell/
    └── feature/
```

This structure is intentionally more granular than a single large shared library.

Each library should have one primary responsibility.

---

# 4. Library Categories

## 4.1 Domain libraries

Domain libraries contain:

* entities;
* value objects;
* repository interfaces;
* command input types;
* domain errors;
* pure mapping contracts where necessary.

They must not depend on:

* Angular components;
* Supabase;
* browser APIs;
* Realtime channels;
* generated database types.

Examples:

```text
libs/rooms/domain
libs/messages/domain
libs/auth/domain
```

---

## 4.2 Data-access libraries

Data-access libraries contain:

* repository implementations;
* Supabase RPC calls;
* query mapping;
* Realtime adapters;
* authentication adapters;
* error translation;
* infrastructure-specific dependency injection providers.

They may depend on:

* domain libraries;
* Supabase client;
* generated database types;
* shared utilities.

They must not depend on feature UI libraries.

---

## 4.3 Feature libraries

Feature libraries contain:

* route components;
* feature components;
* Signal Stores;
* orchestration;
* view-model composition;
* user interactions.

They may depend on:

* domain libraries;
* data-access public APIs;
* shared UI;
* shared utilities.

They must not import generated database types or the raw Supabase client.

---

## 4.4 Infrastructure libraries

Infrastructure libraries contain:

* Supabase client creation;
* generated database types;
* low-level Realtime helpers;
* environment configuration.

They should expose narrow APIs and not leak infrastructure types into features.

---

## 4.5 Shared libraries

Shared libraries contain only genuinely reusable concerns.

Examples:

```text
shared/util
shared/ui
shared/testing
```

Avoid placing domain-specific code in `shared`.

A type used by rooms and messages is not automatically shared; it should remain with the domain that owns it unless it is truly cross-cutting.

---

# 5. Proposed Nx Tags

Recommended tags:

```text
scope:auth
scope:profiles
scope:rooms
scope:messages
scope:realtime
scope:presence
scope:typing
scope:supabase
scope:shared
scope:app-shell
```

Type tags:

```text
type:domain
type:data-access
type:feature
type:ui
type:util
type:infra
type:testing
```

Example:

```json
{
  "tags": ["scope:rooms", "type:domain"]
}
```

---

# 6. Dependency Rules

Recommended dependency direction:

```text
feature
    ↓
data-access
    ↓
domain
```

Infrastructure relation:

```text
data-access
    ↓
supabase/client
    ↓
supabase/generated-types
```

Shared utilities may be used where appropriate:

```text
domain → shared/util
data-access → shared/util
feature → shared/ui
feature → shared/util
```

Forbidden dependencies:

```text
domain → data-access
domain → feature
domain → supabase
feature → generated database types
feature → raw Supabase client
shared → feature-specific domain
```

---

# 7. Application Shell

## 7.1 Responsibility

The app shell owns:

* root layout;
* authentication gate;
* route outlet;
* top-level navigation;
* global loading state;
* global error boundary;
* room sidebar composition.

It must not own detailed room or message business logic.

---

## 7.2 Suggested routes

```text
/
    redirect based on auth state

/auth
    sign-in

/rooms
    room list

/rooms/:roomId
    room view
```

An archived room may use the same route:

```text
/rooms/:roomId
```

The room state determines whether editing and new messages are disabled.

---

# 8. Supabase Client Ownership

## 8.1 Single client provider

The raw Supabase client should be created in:

```text
libs/supabase/client
```

This library owns:

* client initialization;
* environment values;
* Auth session persistence configuration;
* low-level client injection token.

The application should create one browser client instance.

---

## 8.2 Public API

The library may expose:

```ts
export const SUPABASE_CLIENT = new InjectionToken<SupabaseClient<Database>>(
  'SUPABASE_CLIENT'
);

export function provideSupabaseClient(): EnvironmentProviders;
```

Feature code should not inject this token directly.

Only data-access and infrastructure libraries should consume it.

---

## 8.3 Environment configuration

The browser environment contains only:

```text
Supabase project URL
Supabase publishable or anonymous key
```

It must never contain:

```text
service-role key
database password
migration credentials
```

---

# 9. Generated Database Types

## 9.1 Location

Recommended library:

```text
libs/supabase/generated-types
```

Suggested generated file:

```text
libs/supabase/generated-types/src/lib/database.types.ts
```

---

## 9.2 Responsibility

This library contains:

* generated `Database` type;
* generated table row types;
* generated insert and update types;
* generated RPC function signatures.

It contains no handwritten domain logic.

---

## 9.3 Usage restriction

Generated types may be used by:

```text
supabase/client
data-access libraries
testing infrastructure
```

They must not be imported by:

```text
feature libraries
UI components
domain libraries
```

---

## 9.4 Why generated rows are not domain models

A database row reflects persistence concerns such as:

* nullable columns;
* snake_case naming;
* generated timestamps as strings;
* deleted message body as `''`;
* infrastructure-level RPC signatures.

The domain model should represent application meaning rather than raw storage shape.

---

# 10. Domain Identifiers

Use branded identifier types to prevent accidental cross-entity assignment.

Example:

```ts
export type UserId = string & { readonly __brand: 'UserId' };
export type RoomId = string & { readonly __brand: 'RoomId' };
export type MessageId = string & { readonly __brand: 'MessageId' };
```

Prefer helper functions for conversion at infrastructure boundaries:

```ts
export const toUserId = (value: string): UserId => value as UserId;
export const toRoomId = (value: string): RoomId => value as RoomId;
export const toMessageId = (value: string): MessageId => value as MessageId;
```

Branding should remain lightweight.

Do not create complex runtime classes for UUID identifiers.

---

# 11. Date Representation

Repository interfaces should return:

```text
JavaScript Date
```

rather than raw database timestamp strings.

Mapping occurs in the data-access layer.

Example:

```ts
createdAt: new Date(row.created_at)
```

This keeps time parsing out of UI and Signal Stores.

All dates remain UTC-based instants.

Display formatting is handled by the UI.

---

# 12. Profile Domain Model

Recommended model:

```ts
export interface Profile {
  readonly id: UserId;
  readonly displayName: string;
  readonly avatarUrl: string | null;
  readonly status: string | null;
  readonly createdAt: Date;
  readonly updatedAt: Date;
}
```

Command input:

```ts
export interface UpdateProfileInput {
  readonly displayName: string;
  readonly avatarUrl: string | null;
  readonly status: string | null;
}
```

Repository:

```ts
export interface ProfileRepository {
  getCurrentProfile(): Promise<Profile>;
  getProfilesByIds(ids: readonly UserId[]): Promise<readonly Profile[]>;
  updateOwnProfile(input: UpdateProfileInput): Promise<Profile>;
}
```

Stage 1 does not require:

```text
getAllProfiles()
searchProfiles()
deleteProfile()
```

---

# 13. Room Domain Model

Recommended model:

```ts
export interface Room {
  readonly id: RoomId;
  readonly name: string;
  readonly normalizedName: string;
  readonly description: string | null;
  readonly createdBy: UserId;
  readonly createdAt: Date;
  readonly updatedAt: Date;
  readonly archivedAt: Date | null;
}
```

Derived helper:

```ts
export const isRoomArchived = (room: Room): boolean =>
  room.archivedAt !== null;
```

---

## 13.1 Room command inputs

```ts
export interface CreateRoomInput {
  readonly name: string;
  readonly description: string | null;
}

export interface UpdateRoomInput {
  readonly roomId: RoomId;
  readonly name: string;
  readonly description: string | null;
}

export interface ArchiveRoomInput {
  readonly roomId: RoomId;
}
```

---

## 13.2 Room repository

```ts
export interface RoomRepository {
  getActiveRooms(): Promise<readonly Room[]>;
  getRoomById(roomId: RoomId): Promise<Room | null>;
  createRoom(input: CreateRoomInput): Promise<Room>;
  updateRoom(input: UpdateRoomInput): Promise<Room>;
  archiveRoom(input: ArchiveRoomInput): Promise<Room>;
}
```

Stage 1 does not require:

```text
restoreRoom
deleteRoom
getRoomsByOwner
joinRoom
leaveRoom
```

---

# 14. Message Domain Model

Messages have two domain states.

## 14.1 Active message

```ts
export interface ActiveMessage {
  readonly kind: 'active';
  readonly id: MessageId;
  readonly roomId: RoomId;
  readonly authorId: UserId;
  readonly body: string;
  readonly createdAt: Date;
  readonly editedAt: Date | null;
}
```

---

## 14.2 Deleted message

```ts
export interface DeletedMessage {
  readonly kind: 'deleted';
  readonly id: MessageId;
  readonly roomId: RoomId;
  readonly authorId: UserId;
  readonly createdAt: Date;
  readonly editedAt: Date | null;
  readonly deletedAt: Date;
}
```

---

## 14.3 Message union

```ts
export type Message = ActiveMessage | DeletedMessage;
```

The deleted domain model intentionally has no body property.

This prevents deleted content from remaining part of the application model.

---

# 15. Message Command Inputs

```ts
export interface CreateMessageInput {
  readonly roomId: RoomId;
  readonly body: string;
}

export interface EditMessageInput {
  readonly messageId: MessageId;
  readonly body: string;
}

export interface DeleteMessageInput {
  readonly messageId: MessageId;
}
```

The client does not provide:

```text
authorId
createdAt
editedAt
deletedAt
```

---

# 16. Message Pagination Contract

## 16.1 Cursor

```ts
export interface MessageCursor {
  readonly createdAt: Date;
  readonly id: MessageId;
}
```

---

## 16.2 Page result

```ts
export interface MessagePage {
  readonly items: readonly Message[];
  readonly nextCursor: MessageCursor | null;
  readonly hasMore: boolean;
}
```

---

## 16.3 Query input

```ts
export interface GetMessagesInput {
  readonly roomId: RoomId;
  readonly limit: number;
  readonly before: MessageCursor | null;
}
```

---

## 16.4 Repository

```ts
export interface MessageRepository {
  getMessages(input: GetMessagesInput): Promise<MessagePage>;
  createMessage(input: CreateMessageInput): Promise<Message>;
  editMessage(input: EditMessageInput): Promise<Message>;
  deleteMessage(input: DeleteMessageInput): Promise<Message>;
}
```

Message creation and editing should normally return `ActiveMessage`.

Deletion returns `DeletedMessage`.

The broader `Message` return type keeps the repository contract aligned with authoritative database state.

---

# 17. Realtime Repository Contract

Persisted message Realtime should not be embedded directly in `MessageRepository`.

Use a separate abstraction.

```ts
export type MessageRealtimeEvent =
  | {
      readonly type: 'created';
      readonly message: Message;
    }
  | {
      readonly type: 'updated';
      readonly message: Message;
    };
```

Repository:

```ts
export interface MessageRealtimeRepository {
  subscribeToRoomMessages(
    roomId: RoomId,
    listener: (event: MessageRealtimeEvent) => void
  ): Promise<() => Promise<void>>;
}
```

The returned function unsubscribes and releases the channel.

---

# 18. Why Realtime Is Separate

Separating Realtime from query repositories prevents:

* subscription lifecycle from polluting query APIs;
* feature stores from depending on Supabase channel objects;
* repository tests from requiring Realtime;
* query and stream errors from becoming one ambiguous contract.

The message store may coordinate both repositories.

---

# 19. Presence Domain Model

Presence is transient and not persisted.

Recommended model:

```ts
export interface PresenceMember {
  readonly userId: UserId;
  readonly joinedAt: Date;
}
```

Room presence state:

```ts
export interface RoomPresence {
  readonly roomId: RoomId;
  readonly members: readonly PresenceMember[];
}
```

Presence must not be modeled as a database entity.

---

# 20. Presence Repository

```ts
export interface PresenceRepository {
  joinRoom(
    roomId: RoomId,
    currentUserId: UserId,
    listener: (presence: RoomPresence) => void
  ): Promise<() => Promise<void>>;
}
```

The repository owns:

* channel creation;
* presence tracking;
* synchronization;
* cleanup.

The feature store receives only domain data and an unsubscribe function.

---

# 21. Typing Domain Model

Typing is transient.

Recommended event:

```ts
export interface TypingEvent {
  readonly roomId: RoomId;
  readonly userId: UserId;
  readonly occurredAt: Date;
}
```

The event contains no draft body.

---

# 22. Typing Repository

```ts
export interface TypingRepository {
  subscribe(
    roomId: RoomId,
    listener: (event: TypingEvent) => void
  ): Promise<() => Promise<void>>;

  publish(roomId: RoomId): Promise<void>;
}
```

The four-second timeout belongs in application state handling, not persisted storage.

---

# 23. Authentication Domain Model

Recommended session state:

```ts
export type AuthState =
  | {
      readonly status: 'initializing';
    }
  | {
      readonly status: 'anonymous';
    }
  | {
      readonly status: 'authenticated';
      readonly userId: UserId;
    };
```

Do not expose the raw Supabase session throughout the application.

---

# 24. Authentication Repository

```ts
export interface AuthRepository {
  getInitialState(): Promise<AuthState>;

  observeAuthState(
    listener: (state: AuthState) => void
  ): () => void;

  signInWithPassword(
    email: string,
    password: string
  ): Promise<AuthState>;

  signUpWithPassword(
    email: string,
    password: string,
    displayName: string
  ): Promise<AuthState>;

  signOut(): Promise<void>;
}
```

If magic links are selected instead of password authentication, the method surface should be adjusted before implementation.

For the initial implementation, use one authentication method only.

---

# 25. Repository Injection Tokens

Each domain library should expose an Angular injection token for its repository contract.

Example:

```ts
export const ROOM_REPOSITORY =
  new InjectionToken<RoomRepository>('ROOM_REPOSITORY');
```

Data-access libraries provide implementations:

```ts
export function provideSupabaseRoomRepository(): Provider {
  return {
    provide: ROOM_REPOSITORY,
    useClass: SupabaseRoomRepository
  };
}
```

This allows:

* feature tests to provide fakes;
* infrastructure to remain replaceable;
* UI code to depend on contracts.

---

# 26. Repository Implementation Responsibilities

Supabase repository implementations own:

* SQL query construction through Supabase client;
* RPC invocation;
* generated-type usage;
* row-to-domain mapping;
* timestamp conversion;
* database error translation;
* result validation where useful.

They must not own:

* UI notifications;
* navigation;
* component state;
* user-facing message strings;
* optimistic view state.

---

# 27. Row Mapping

Each data-access library should define explicit mapper functions.

Example:

```ts
function mapRoomRow(row: RoomRow): Room;
```

Message mapping must interpret deletion state:

```ts
function mapMessageRow(row: MessageRow): Message {
  if (row.deleted_at !== null) {
    return {
      kind: 'deleted',
      id: toMessageId(row.id),
      roomId: toRoomId(row.room_id),
      authorId: toUserId(row.author_id),
      createdAt: new Date(row.created_at),
      editedAt: row.edited_at ? new Date(row.edited_at) : null,
      deletedAt: new Date(row.deleted_at)
    };
  }

  return {
    kind: 'active',
    id: toMessageId(row.id),
    roomId: toRoomId(row.room_id),
    authorId: toUserId(row.author_id),
    body: row.body,
    createdAt: new Date(row.created_at),
    editedAt: row.edited_at ? new Date(row.edited_at) : null
  };
}
```

Deleted message bodies must not be copied into the domain object.

---

# 28. Error Model

## 28.1 Domain-facing errors

Recommended error union:

```ts
export type ChatHubError =
  | { readonly code: 'authentication-required' }
  | { readonly code: 'profile-not-found' }
  | { readonly code: 'room-not-found' }
  | { readonly code: 'room-already-archived' }
  | { readonly code: 'room-name-conflict' }
  | { readonly code: 'message-not-found' }
  | { readonly code: 'message-already-deleted' }
  | { readonly code: 'message-create-in-archived-room' }
  | { readonly code: 'message-edit-in-archived-room' }
  | { readonly code: 'invalid-input'; readonly field?: string }
  | { readonly code: 'network-error' }
  | { readonly code: 'unexpected-error'; readonly cause?: unknown };
```

---

## 28.2 Infrastructure error mapping

Supabase errors should be mapped in data-access libraries.

Examples:

```text
ROOM_NAME_CONFLICT
    → room-name-conflict

MESSAGE_ALREADY_DELETED
    → message-already-deleted

authentication or JWT failure
    → authentication-required

network transport failure
    → network-error
```

Feature stores should not inspect PostgreSQL constraint names or Supabase error objects.

---

## 28.3 User-facing messages

User-facing text belongs in feature or UI layers.

Example:

```text
room-name-conflict
    → "A room with this name already exists."
```

The domain error remains independent of presentation language.

---

# 29. Signal Store Principles

Signal Stores should:

* own feature state;
* expose readonly computed state;
* coordinate repository calls;
* manage loading and error state;
* apply Realtime updates;
* clean up subscriptions;
* avoid storing raw infrastructure objects.

Signal Stores should not:

* create Supabase clients;
* construct database queries;
* inspect database constraint names;
* expose writable signals to components;
* duplicate entity state unnecessarily.

---

# 30. Auth Store

Recommended state:

```ts
interface AuthStoreState {
  readonly auth: AuthState;
  readonly loading: boolean;
  readonly error: ChatHubError | null;
}
```

Responsibilities:

* initialize session;
* observe auth changes;
* sign in;
* sign up;
* sign out;
* clear user-specific state on sign-out.

Computed values:

```text
isInitializing
isAuthenticated
currentUserId
```

---

# 31. Room List Store

Recommended state:

```ts
interface RoomListState {
  readonly rooms: readonly Room[];
  readonly loading: boolean;
  readonly loaded: boolean;
  readonly error: ChatHubError | null;
}
```

Responsibilities:

* load active rooms;
* create room;
* update room in collection;
* archive room and remove it from active list;
* preserve deterministic ordering.

Suggested ordering:

```text
normalizedName ascending
id ascending
```

---

# 32. Current Room Store

Recommended state:

```ts
interface CurrentRoomState {
  readonly roomId: RoomId | null;
  readonly room: Room | null;
  readonly loading: boolean;
  readonly error: ChatHubError | null;
}
```

Responsibilities:

* load room by route identifier;
* expose archived state;
* update room metadata;
* archive room;
* coordinate route-level availability.

Computed values:

```text
isArchived
canEditRoom
canPostMessages
```

Ownership checks may be represented in computed state using the authenticated user ID.

The database remains authoritative.

---

# 33. Message Store

Recommended state:

```ts
interface MessageState {
  readonly roomId: RoomId | null;
  readonly messages: readonly Message[];
  readonly loadingInitial: boolean;
  readonly loadingOlder: boolean;
  readonly sending: boolean;
  readonly nextCursor: MessageCursor | null;
  readonly hasMore: boolean;
  readonly error: ChatHubError | null;
}
```

Responsibilities:

* load initial page;
* load older page;
* send message;
* edit message;
* delete message;
* subscribe to Realtime;
* merge query and Realtime results;
* deduplicate by ID;
* preserve chronological order;
* clear state when room changes.

---

# 34. Message Ordering

Repository pages may be loaded newest-first for index efficiency.

The store may expose messages in chronological display order.

Recommended invariant:

```text
store messages:
createdAt ascending
id ascending
```

The repository converts database query order as necessary.

All merge operations must use the same ordering rule.

---

# 35. Realtime Merge Rules

When a Realtime event arrives:

## Created message

* insert when ID is absent;
* replace when ID already exists;
* sort deterministically.

## Updated message

* replace the existing message by ID;
* insert if not already loaded and relevant to the current room;
* deleted state replaces active state completely.

## Duplicate event

* no duplicate row is created.

The database row is authoritative over optimistic local state.

---

# 36. Optimistic Message Creation

Stage 1 should initially avoid complex optimistic message creation.

Recommended behavior:

```text
submit command
    ↓
receive authoritative created row
    ↓
insert into store
    ↓
deduplicate later Realtime event
```

This is simpler and avoids temporary client-generated message IDs.

Optimistic rendering may be added after the basic flow is stable.

---

# 37. Message Edit and Delete Updates

After successful command execution:

```text
repository returns authoritative row
    ↓
store replaces message by ID
```

A later Realtime event with the same state is deduplicated.

Delete handling must remove the body from state immediately by replacing:

```text
ActiveMessage
```

with:

```text
DeletedMessage
```

---

# 38. Presence Store

Recommended state:

```ts
interface PresenceState {
  readonly roomId: RoomId | null;
  readonly members: readonly PresenceMember[];
  readonly connected: boolean;
}
```

Responsibilities:

* join current room presence;
* leave previous room;
* update member list;
* clear state on disconnect;
* not persist state across application reloads.

Presence should be initialized only for active rooms.

---

# 39. Typing Store

Recommended state:

```ts
interface TypingState {
  readonly roomId: RoomId | null;
  readonly typingUserIds: readonly UserId[];
}
```

Responsibilities:

* subscribe to typing events;
* ignore current user's own reflected events if necessary;
* refresh expiration timer on each event;
* remove user after four seconds;
* clear all timers when room changes;
* throttle outgoing typing events.

---

## 39.1 Outgoing typing throttle

Recommended behavior:

```text
publish at most once per 1–2 seconds while typing
```

This avoids one network event per keystroke.

The visible typing timeout remains:

```text
4 seconds
```

---

# 40. Store Lifecycle

Room-specific stores must clean up when:

* route room ID changes;
* user signs out;
* component scope is destroyed;
* subscription fails irrecoverably.

Cleanup includes:

* Realtime unsubscribe;
* presence leave;
* typing unsubscribe;
* timer cancellation;
* room-specific state reset.

---

# 41. Store Scope

Recommended scope:

## Root-scoped

```text
AuthStore
RoomListStore
```

## Route or feature-scoped

```text
CurrentRoomStore
MessageStore
PresenceStore
TypingStore
```

Room-specific stores should not retain multiple rooms' full message histories in Stage 1.

---

# 42. Feature Composition

Recommended room route composition:

```text
RoomPageComponent
├── RoomHeaderComponent
├── MessageListComponent
├── MessageComposerComponent
├── PresenceIndicatorComponent
└── TypingIndicatorComponent
```

Components consume store state and invoke store methods.

They do not call repositories directly.

---

# 43. UI Library Boundaries

Shared UI should contain only reusable presentation primitives.

Examples:

```text
Button
TextField
Dialog
Avatar
Spinner
EmptyState
ErrorBanner
```

Domain-specific components remain with their feature.

Examples:

```text
MessageBubble
RoomListItem
TypingIndicator
RoomArchiveBanner
```

These should not be moved to `shared/ui` merely because they are components.

---

# 44. Authentication Flow

Recommended initial flow:

```text
application starts
    ↓
AuthStore loads initial session
    ↓
authenticated:
    load current profile
    load active rooms

anonymous:
    navigate to /auth
```

On sign-out:

* clear profile state;
* clear room state;
* clear message state;
* unsubscribe Realtime;
* clear presence and typing state;
* navigate to `/auth`.

---

# 45. Profile Loading

The application needs the current profile after authentication.

Recommended ownership:

```text
ProfileStore
```

or a small current-profile slice associated with Auth.

Preferred Stage 1 decision:

```text
Create a dedicated CurrentProfileStore.
```

Responsibilities:

* load current profile;
* update own profile;
* expose display name and avatar;
* clear on sign-out.

This keeps Auth identity separate from application profile data.

---

# 46. Profile Cache for Message Authors

Message lists require author profiles.

Recommended Stage 1 approach:

```text
ProfileDirectoryStore
```

State:

```ts
interface ProfileDirectoryState {
  readonly profilesById: Readonly<Record<UserId, Profile>>;
  readonly loadingIds: readonly UserId[];
}
```

Responsibilities:

* accept author IDs from messages;
* fetch missing profiles in batches;
* cache profile records;
* expose lookup by ID.

Because all profiles are authenticated-readable, no membership filtering is needed.

---

# 47. Realtime Reconnection Strategy

Realtime is not the sole source of truth.

On reconnection:

1. reconnect the subscription;
2. reload the newest message page;
3. merge by message ID;
4. replace stale state with authoritative rows;
5. continue receiving events.

Do not attempt to reconstruct all missed changes solely from channel history.

---

# 48. Repository Testing

Each repository implementation should be integration-tested against local Supabase.

Test:

* row mapping;
* date conversion;
* RPC argument mapping;
* error translation;
* pagination cursor mapping;
* deleted-message mapping;
* Realtime event mapping;
* subscription cleanup.

Fake repositories should be used for Signal Store unit tests.

---

# 49. Signal Store Testing

Store tests should verify:

## Auth

* initialization;
* sign-in;
* sign-out;
* error state;
* cleanup.

## Rooms

* load;
* create;
* update;
* archive;
* list replacement.

## Messages

* initial load;
* older-page append;
* deduplication;
* Realtime creation;
* Realtime update;
* deletion replacement;
* room change cleanup.

## Presence and typing

* subscription lifecycle;
* timeout behavior;
* cleanup;
* archived-room disablement.

---

# 50. Repository Fake Design

Domain libraries or testing libraries may expose simple in-memory fakes.

Example:

```ts
export class FakeRoomRepository implements RoomRepository {
  // configurable deterministic behavior
}
```

Fakes should support:

* predefined results;
* injected errors;
* recorded calls;
* controlled async completion.

Avoid mocking the Supabase client directly in feature tests.

---

# 51. Public API Discipline

Each Nx library should export only intended contracts through:

```text
src/index.ts
```

or the configured public entry point.

Avoid deep imports such as:

```text
libs/rooms/data-access/src/lib/internal/room.mapper
```

Consumers should import only stable public APIs.

---

# 52. Suggested Library Responsibilities

## `auth/domain`

* `AuthState`;
* `AuthRepository`;
* auth-specific errors if separate.

## `auth/data-access`

* `SupabaseAuthRepository`;
* auth-state mapping;
* providers.

## `auth/feature`

* sign-in page;
* sign-up page;
* `AuthStore`.

---

## `profiles/domain`

* `Profile`;
* `ProfileRepository`;
* profile inputs;
* identifiers if centrally owned.

## `profiles/data-access`

* `SupabaseProfileRepository`;
* profile row mapping.

---

## `rooms/domain`

* `Room`;
* room repository;
* room commands;
* room identifier.

## `rooms/data-access`

* Supabase query and RPC implementation;
* room mapping;
* error translation.

## `rooms/feature-list`

* room list page;
* room creation;
* room list store.

## `rooms/feature-room`

* room route;
* room header;
* archive and edit interactions;
* current room store.

---

## `messages/domain`

* message union;
* pagination;
* repository interfaces;
* message identifier.

## `messages/data-access`

* query repository;
* RPC implementation;
* mapping.

## `messages/feature`

* message list;
* composer;
* edit/delete interactions;
* message store.

---

## `realtime/data-access`

* shared low-level channel lifecycle helpers;
* connection error normalization;
* optional subscription registry.

This library should not contain message-domain logic that belongs in `messages/data-access`.

---

## `presence/domain`

* presence models;
* repository contract.

## `presence/data-access`

* Supabase Presence implementation.

---

## `typing/domain`

* typing event;
* repository contract.

## `typing/data-access`

* Supabase Broadcast implementation.

---

# 53. Identifiers Ownership

Avoid defining the same `UserId` in multiple libraries.

Recommended location:

```text
libs/shared/util-identifiers
```

or:

```text
libs/shared/domain-identifiers
```

Preferred simpler Stage 1 structure:

```text
libs/shared/util
```

Export:

```text
UserId
RoomId
MessageId
conversion helpers
```

This is genuinely cross-domain.

Do not place full entities there.

---

# 54. Validation Strategy

Client validation improves UX but does not replace database validation.

Feature forms should validate:

```text
display name:
nonblank
<= 80

room name:
nonblank
<= 80

room description:
<= 500

message body:
nonblank
<= 4000
```

The repository and database remain authoritative.

A server rejection must still be handled.

---

# 55. Form Models

Form state should remain local to the component or feature store.

Do not put every text input into global Signal Store state.

Examples:

```text
room creation form:
component-local

message composer draft:
component-local

profile edit form:
feature-local
```

Draft message text must not be persisted in the database or typing payload.

---

# 56. Loading and Error State

Stores should model loading explicitly.

Avoid a single global loading flag.

Examples:

```text
loadingInitial
loadingOlder
sending
updating
archiving
```

Errors should be scoped to the operation where practical.

For Stage 1, one feature error field is acceptable if it is cleared deliberately before new operations.

---

# 57. Routing and Data Loading

The room route should:

1. parse `roomId`;
2. validate basic UUID shape;
3. load room;
4. initialize messages;
5. initialize Realtime;
6. initialize presence and typing only if active.

Invalid or missing rooms should render a not-found state.

A router resolver is optional.

Preferred Stage 1 approach:

```text
route component + route-scoped stores
```

This keeps loading behavior visible and testable.

---

# 58. Archived Room UI Behavior

When room is archived:

* show archive banner;
* disable message composer;
* disable room editing;
* stop presence participation;
* stop typing broadcast;
* keep message history visible;
* allow current author to delete own messages.

The UI should derive these capabilities from:

* room lifecycle;
* current user ID;
* message ownership.

The database remains the final enforcement layer.

---

# 59. Capability Helpers

Pure domain helpers may improve consistency.

Examples:

```ts
export const canEditRoom = (
  room: Room,
  currentUserId: UserId
): boolean =>
  room.archivedAt === null &&
  room.createdBy === currentUserId;
```

```ts
export const canEditMessage = (
  message: Message,
  room: Room,
  currentUserId: UserId
): boolean =>
  message.kind === 'active' &&
  room.archivedAt === null &&
  message.authorId === currentUserId;
```

```ts
export const canDeleteMessage = (
  message: Message,
  currentUserId: UserId
): boolean =>
  message.kind === 'active' &&
  message.authorId === currentUserId;
```

These helpers support UI behavior only.

They do not replace database authorization.

---

# 60. Rejected Architectural Alternatives

## 60.1 Direct Supabase calls from components

Rejected.

Reason:

* infrastructure leaks into UI;
* error mapping is duplicated;
* tests become difficult;
* generated types spread throughout the application.

---

## 60.2 One global application store

Rejected.

Reason:

* unrelated features become coupled;
* room-specific lifecycle becomes difficult;
* subscription cleanup becomes fragile;
* tests become broad and slow.

---

## 60.3 Database rows as domain entities

Rejected.

Reason:

* snake_case leaks into Angular;
* raw timestamp strings propagate;
* deleted bodies remain representable;
* database nullability dictates UI design;
* persistence and domain concerns become coupled.

---

## 60.4 Realtime as the only message-loading mechanism

Rejected.

Reason:

* reconnect gaps;
* no historical pagination;
* no durable event log;
* initial page still requires a query.

---

## 60.5 Presence stored in PostgreSQL

Rejected.

Reason:

* presence is transient;
* frequent writes are unnecessary;
* disconnect cleanup is difficult;
* Supabase Presence is designed for this concern.

---

## 60.6 Typing state in Signal Store globally

Rejected.

Typing state is room-scoped and ephemeral.

It belongs in a route-scoped store with timers and cleanup.

---

## 60.7 Large generic `shared` library

Rejected.

Reason:

* unclear ownership;
* circular dependencies;
* accidental coupling;
* domain erosion.

---

# 61. Initial Implementation Order

Implementation should proceed vertically but begin with infrastructure.

## Phase 1: Database and generated types

1. initialize local Supabase;
2. implement migrations;
3. implement database tests;
4. generate database types.

---

## Phase 2: Angular infrastructure

5. create `supabase/generated-types`;
6. create `supabase/client`;
7. configure providers;
8. add environment policy.

---

## Phase 3: Authentication and profile

9. create auth domain;
10. implement auth repository;
11. implement Auth Store;
12. build sign-in and sign-up UI;
13. create profile domain;
14. implement current profile loading.

---

## Phase 4: Rooms

15. create room domain;
16. implement room repository;
17. implement Room List Store;
18. build room list;
19. implement room creation;
20. implement room route;
21. implement update and archive.

---

## Phase 5: Messages

22. create message domain;
23. implement message repository;
24. implement pagination;
25. implement Message Store;
26. build message list;
27. build message composer;
28. implement edit;
29. implement delete.

---

## Phase 6: Realtime

30. implement message Realtime repository;
31. connect subscription lifecycle;
32. implement merge and deduplication;
33. test reconnect synchronization.

---

## Phase 7: Presence and typing

34. implement presence domain and repository;
35. implement Presence Store;
36. implement typing domain and repository;
37. implement Typing Store;
38. add active-room-only lifecycle.

---

# 62. First Vertical Slice

The first usable vertical slice should be:

```text
authenticated user
    ↓
load active rooms
    ↓
open room
    ↓
load first message page
    ↓
create message
    ↓
see authoritative result
```

Do not begin with:

* room editing;
* archive UI;
* Realtime;
* presence;
* typing.

Those should be added after the basic persisted flow works.

---

# 63. Acceptance Criteria

The Angular architecture is accepted when:

* domain libraries contain no Supabase dependencies;
* feature libraries contain no generated database imports;
* the raw Supabase client is owned by one infrastructure library;
* repositories define all database interaction boundaries;
* generated rows are mapped to domain models;
* deleted messages have no body in the domain;
* repository errors are translated to stable application errors;
* feature state is owned by Signal Stores;
* room-specific stores are route-scoped;
* Realtime, Presence, and Typing use separate abstractions;
* Realtime is not treated as the source of truth;
* all subscriptions have explicit cleanup;
* Nx tags enforce dependency direction;
* UI components call stores rather than repositories;
* service-role credentials never enter the browser;
* implementation begins with the database and generated types;
* the first vertical slice excludes premature Realtime and presence complexity.

---

# 64. Architecture Completion

The Stage 1 pre-implementation architecture is now complete.

Completed documents:

```text
1. Stage 1 Domain Decisions
2. Stage 1 PostgreSQL Schema Specification
3. Stage 1 Database Commands and Immutability Enforcement
4. Stage 1 Row Level Security and Database Grants
5. Stage 1 Migration Plan and Database Test Strategy
6. Stage 1 Angular Architecture and Repository Contracts
```

The next step is implementation.

Recommended first implementation task:

```text
Initialize and validate the local Supabase development environment.
```

That task should include:

* required tooling;
* `supabase init`;
* `supabase/config.toml`;
* root package scripts;
* environment files;
* local startup;
* database reset;
* migration creation workflow;
* generated type command;
* CI considerations.
