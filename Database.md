This document explains the Prisma schema, the purpose of each model, how they relate, and how rotation, matchings, and placements work.

---

## Overview

- The database is SQLite (`datasource db { provider = "sqlite" }`).
- Core domains:
  - Users & sessions for authentication/authorization.
  - Groups with members, ordered in a single global rotation ring.
  - Jobs (tasks). Each job holds its own pointer into the ring to determine which group is currently assigned.
  - GroupJob stores the current assignment of a job to a group (one row per job).
  - JobPlacement stores grid coordinates for rendering jobs on a board in the UI.

---

## Models

### User
Fields:
- id: Int @id @default(autoincrement())
- email: String @unique
- name: String
- password: String
- role: String
- sessions: Session[] (relation)
- createdAt: DateTime @default(now())
- updatedAt: DateTime @updatedAt

Purpose:
- Stores application users. Role can be ADMIN/USER (string-based).
- Password contains the password hash.

---

### Session
Fields:
- id: String @id (random token stored in cookie)
- userId: Int (→ User.id)
- user: User @relation(...)
- createdAt: DateTime @default(now())
- expiresAt: DateTime

Indexes:
- @@index([userId])
- @@index([expiresAt])

Purpose:
- HttpOnly cookie-based session storage.
- Deleting a user cascades sessions.

---

### Group
Fields:
- id: Int @id @default(autoincrement())
- name: String @unique
- rotationIndex: Int @unique
- members: Member[] (relation)
- createdAt: DateTime @default(now())
- assignments: GroupJob[] (relation)

Purpose:
- Represents a team/patrol.
- rotationIndex defines the global ring order (0..N−1). The ring lives on groups.

Key rules:
- rotationIndex must be unique, forming a total order across all groups.
- Changing the ring is done by reassigning rotationIndex values (e.g., reorder endpoint).

---

### Member
Fields:
- id: Int @id @default(autoincrement())
- name: String
- groupId: Int
- group: Group @relation(...)
Constraints:
- @@unique([groupId, name]) to avoid duplicate member names in the same group.

Purpose:
- A person belonging to exactly one group.

---

### Job
Fields:
- id: Int @id @default(autoincrement())
- name: String @unique
- icon: String? 
- rotationPointer: Int @default(0)
- description: String?
- createdAt: DateTime @default(now())
- current: GroupJob? (relation)
- placements: JobPlacement[] (relation)

Purpose:
- A task to be performed (e.g., kitchen, toilets, hall).
- rotationPointer indicates where this specific job sits inside the global group ring.

Key rules:
- rotationPointer is always interpreted modulo the number of groups in the ring.

---

### GroupJob (current matching)
Fields:
- id: Int @id @default(autoincrement())
- groupId: Int (→ Group.id)
- jobId: Int @unique (→ Job.id)
- createdAt: DateTime @default(now())
- group: Group @relation(...)
- job: Job @relation(...)
Constraints:
- @@unique([groupId, jobId]) prevents duplicate pairings.
- jobId is unique → a given job can be matched to at most one group at a time.

Purpose:
- Stores the current assignment Job → Group.
- Updated on rotation or manual override.

---

### JobPlacement (UI grid layout)
Fields:
- id: Int @id @default(autoincrement())
- jobId: Int (→ Job.id)
- row: Int @default(1)
- col: Int @default(1)
- rowSpan: Int @default(1)
- colSpan: Int @default(1)
- job: Job @relation(...)
Constraints:
- @@unique([jobId]) ensures one placement per job (extendable to multiple boards later).

Purpose:
- Stores where each job card is placed on a responsive grid in the UI.
- If a job has no placement, the UI can fall back to ring order or a default layout.

---

## Relationships Summary

- User 1—* Session
- Group 1—* Member
- Group 1—* GroupJob
- Job 1—0/1 GroupJob
- Job 1—0/1 JobPlacement

Conceptually:
- The ring is defined by Group.rotationIndex across all groups.
- Each Job.rotationPointer indicates the job’s current position in that ring.
- GroupJob materializes the current assignment for fast querying and UI rendering.

---

## Rotation Model

Global ring:
- All groups are sorted by rotationIndex ascending to form the ring array:
  ring = [groupIdAtIndex0, groupIdAtIndex1, ..., groupIdAtIndexN-1]
- rotationIndex is unique and continuous (recommended 0..N−1), but code should rely on sort order rather than assuming no gaps.

Per-job pointer:
- Each job has rotationPointer $\in [0, ..., N-1]$ (after normalization $% N$).
- Current group for Job j is ring[rotationPointer].
- Rotation step k: $rotationPointer = (rotationPointer + k) %  N$.
- After rotating, GroupJob is upserted to reflect the new assignment.

Why ring on groups:
- Groups are the entities being rotated over; jobs reference positions in that shared ring.
- Reordering/removing/adding groups is $O$(#groups) without touching all jobs (jobs just keep pointers).

---

## Deletion & Cascade Behavior

- Deleting a Group cascades Members and GroupJob rows (current matchings to that group).
- Deleting a Job cascades its GroupJob and JobPlacement.
- Deleting a User cascades Sessions.

---