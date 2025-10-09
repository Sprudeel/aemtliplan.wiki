## GET /api/setup

**Purpose**: Determine if the app is bootstrapped (i.e., whether the first user exists).  
**Returns**: { initialized: boolean }

---

## POST /api/auth/register

**Purpose**: Create a user.  
- If no users exist yet: create the first ADMIN account and start a session.  
- If users exist: requires an admin session, creates another user.

**Body**:
```json
{ "email": "a@b.com", "password": "passwort", "name": "Tarantula", "role": "USER" }
```

**Returns**: { id, email, name, role }

---

## POST /api/auth/login

**Purpose**: Log in a user and set HttpOnly session cookie.  

**Body**:
```json
{ "email": "a@b.com", "password": "passwort" }
```

**Returns**: { id, email, name, role }

---

## POST /api/auth/logout

**Purpose**: Invalidate the current session.  
**Returns**: { ok: true }

---

## GET /api/auth/me

**Purpose**: Return current logged-in user or null.  
**Returns**: { id, email, name, role } | null

---

## GET /api/groups

**Purpose**: List all groups with members.  
**Returns**: Group[]

---

## POST /api/groups

**Purpose**: Create a group with members.  

**Body**:
```json
{ "name": "Gruppe 1", "members": ["Tarantula","Mogli"] }
```

**Returns**: Group with its members.

---

## POST /api/groups/update

**Purpose**: Update a group name and replace its members.  

**Body**:
```json
{ "id": 1, "name": "Gruppe 2", "members": ["Tarantula","Gecko", "Fuchs"] }
```

**Returns**: Updated group with members.

---

## POST /api/groups/delete

**Purpose**: Delete a group (and cascade members + matchings).  

**Body**:
```json
{ "id": 1 }
```

**Returns**: Deleted group.

---

## GET /api/jobs

**Purpose**: List all jobs.  
**Returns**: Job[]

---

## POST /api/jobs

**Purpose**: Create a job.  

**Body**:
```json
{ "name": "Küche aufräumen", "icon": "🍽️", "description": "Abwaschen & Flächen putzen" }
```

**Returns**: Created job.

---

## GET /api/matchings

**Purpose**: List all current matchings (Job → Group).  
**Returns**: GroupJob[] with joined job and group (and group.members)

---

## POST /api/matching

**Purpose**: Assign or update a job’s group.  

**Body**:
```json
{ "jobId": 3, "groupId": 2 }
```

**Returns**: Matching with job and group.

---

## POST /api/matching/delete

**Purpose**: Unassign a job.  

**Body**:
```json
{ "jobId": 3 }
```

**Returns**: Deleted matching.

---

## GET /api/matching/new

**Purpose**: Provide data for a "create matching" UI.  

**Returns**:
```json
{
  "groups": [ { "id": 1, "name": "Füchse", "rotationIndex": 0, "members": [...] } ],
  "availableJobs": [ { "id": 2, "name": "Küche aufräumen" } ]
}
```

---

## POST /api/groups/reorder

**Purpose**: Reorder the global rotation ring (set rotationIndex for all groups).  

**Body**:
```json
{ "order": [5,2,8,3] }
```

**Returns**: { ok: true, count: number }

---

## POST /api/jobs/rotationorder

**Purpose**: Takes all jobs and updates their rotation order. It also verifies that the ring stays consistent.

**Body**:
```json
{ "id": 1, "pointer": 2 }
...
```

**Returns**: { ok: true, count: "length of jobs" }

---

## POST /api/jobs/rotation-pointer

**Purpose**: Set a job’s pointer within the rotation ring.  

**Body**:
```json
{ "id": 1, "pointer": 2 }
```

**Returns**: { id, name, rotationPointer }

---

## POST /api/matching/rotate

**Purpose**: Rotate one or more jobs along the ring and update matchings.  

**Body**:
```json
{ "jobIds": [1,2,3], "step": 1 }
```

- jobIds optional; if omitted, rotate all jobs.  
- step defaults to 1.

**Returns**: { updated: number }