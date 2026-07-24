# Stage 1 Domain Model

## Purpose

This document defines the initial domain model for the chat application before
the model is implemented in PostgreSQL, Supabase Row Level Security, Angular,
or Signal Store.

Stage 1 focuses on a minimal public-channel chat experience.

## Scope

Stage 1 includes:

- authenticated users;
- application user profiles;
- one or more workspaces;
- workspace memberships;
- public channels;
- channel memberships;
- text messages;
- realtime message delivery;
- transient user presence.

Stage 1 excludes:

- private channels;
- direct messages;
- threads;
- reactions;
- attachments;
- mentions;
- notifications;
- invitations;
- message search;
- typing indicators;
- advanced workspace administration.

## Entities

### User profile

A user profile contains application-specific information for a Supabase Auth
user.

Properties:

- `id`
- `username`
- `displayName`
- `avatarUrl`
- `createdAt`
- `updatedAt`

The profile ID is the same UUID as the corresponding `auth.users` record.

Authentication credentials and identity-provider data remain owned by
Supabase Auth.

### Workspace

A workspace is the top-level collaboration and authorization boundary.

Properties:

- `id`
- `name`
- `slug`
- `createdBy`
- `createdAt`
- `updatedAt`

A workspace owns channels and workspace memberships.

### Workspace membership

A workspace membership represents a user's participation in a workspace.

Properties:

- `workspaceId`
- `userId`
- `role`
- `joinedAt`

Stage 1 roles:

- `owner`
- `member`

A user may have at most one membership in a workspace.

### Channel

A channel is a named conversation container within a workspace.

Properties:

- `id`
- `workspaceId`
- `name`
- `slug`
- `description`
- `createdBy`
- `createdAt`
- `updatedAt`

All Stage 1 channels are public to members of their workspace.

### Channel membership

A channel membership represents a user's explicit participation in a channel.

Properties:

- `channelId`
- `userId`
- `joinedAt`
- `lastReadAt`

A user may have at most one membership in a channel.

A channel member must also be a member of the parent workspace.

### Message

A message is a plain-text contribution to a channel.

Properties:

- `id`
- `channelId`
- `authorId`
- `content`
- `createdAt`
- `updatedAt`

Stage 1 messages:

- contain plain text only;
- cannot be edited;
- cannot be deleted;
- cannot belong to a thread;
- cannot contain attachments.

### Presence

Presence represents transient user availability.

Properties:

- `userId`
- `status`
- `lastSeenAt`

Presence is managed through Supabase Realtime Presence and is not treated as
authoritative persisted domain data.

## Relationships

```text
Workspace
├── WorkspaceMembership
└── Channel
    ├── ChannelMembership
    └── Message
```

## Cardinality

```text
Workspace 1 ── * Channel
Workspace 1 ── * WorkspaceMembership
Channel   1 ── * Message
Channel   1 ── * ChannelMembership
User      1 ── * Message
User      1 ── * WorkspaceMembership
User      1 ── * ChannelMembership
```
