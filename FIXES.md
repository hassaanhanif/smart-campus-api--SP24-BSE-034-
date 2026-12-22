# Fixes

## Bug 1: Missing comma in ServiceRequest schema
- File: src/models/ServiceRequest.js
- Why it happened: The `priority` field definition was missing a trailing comma before `status`, causing a `SyntaxError` whenever the model was loaded.
- Fix: Added the missing comma after the `priority` field definition.

## Bug 2: Assignment instead of comparison in requireAdmin
- File: src/middleware/auth.js
- Why it happened: `if (req.user.role = 'admin')` assigned `'admin'` to `req.user.role` instead of comparing it, so every logged-in student could access admin-only routes.
- Fix: Changed the assignment operator `=` to strict equality `===`.

## Bug 3: Password hash exposed in User JSON responses
- File: src/models/User.js
- Why it happened: The `User` schema did not strip the `password` field when converting a document to JSON, so register, login, and `/api/auth/me` returned the bcrypt hash.
- Fix: Added a `toJSON` transform on `userSchema` that deletes `ret.password` from serialized user objects.

## Bug 4: Missing ownership check on GET /api/requests/:id
- File: src/routes/requests.js
- Why it happened: Unlike `PUT` and `DELETE`, the single-request `GET` handler did not check `isOwnerOrAdmin`, allowing any student to read another student's request by ID.
- Fix: Added an `isOwnerOrAdmin(req.user, request)` check and returned `403` when unauthorized.

## Bug 5: Workflow allowed skipping status steps
- File: src/utils/workflow.js
- Why it happened: `canTransition` returned `next > current`, which allowed jumping over intermediate statuses instead of moving forward one step at a time.
- Fix: Changed the condition to `next === current + 1` so statuses advance strictly one step at a time.

## Bug 6: Unresolved stats counted Closed requests
- File: src/routes/requests.js
- Why it happened: The aggregation in `GET /api/requests/stats/unresolved-by-category` only excluded `'Resolved'` instead of both finished statuses, so `'Closed'` requests were still counted as open.
- Fix: Updated the `$match` stage to `{ status: { $nin: ['Resolved', 'Closed'] } }`.

## Bug 7: Error handler leaked stack traces and returned 500 for invalid IDs
- File: src/middleware/errorHandler.js
- Why it happened: The error handler always sent `err.stack` in responses and did not map Mongoose `CastError` or `ValidationError` to HTTP `400`.
- Fix: Mapped `CastError` and `ValidationError` to `400`, returned a generic message for `500` errors, and removed `stack` from the JSON response.

## Warning 1: Duplicate schema index on User email
- File: src/models/User.js
- Why it happened: `email` already had `unique: true` on the field definition, and `userSchema.index({ email: 1 }, { unique: true })` declared the same index again, triggering a Mongoose warning.
- Fix: Removed the redundant `userSchema.index({ email: 1 }, { unique: true })` line.
