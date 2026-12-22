---------~~~File containing code fixes for the project (SP24-BSE-007)~~~--------------

## Bug 1: Missing comma in ServiceRequest schema
File: src/models/ServiceRequest.js
 A comma was missing after the `priority` field, causing a `SyntaxError` on startup.
fix : Added the trailing comma after `priority`.

## Bug 2: Assignment instead of comparison in requireAdmin
File: src/middleware/auth.js
 `req.user.role = 'admin'` assigned `'admin'` instead of checking it, letting students access admin routes.
fix :  Changed `=` to `===`.

## Bug 3: Password hash exposed in auth responses
File: src/models/User.js
 `User` did not strip `password` when converted to JSON, so `/register`, `/login`, and `/me` returned the hash.
fix: Added a `toJSON` transform to delete `ret.password`.

## Bug 4: Missing ownership check on GET /api/requests/:id
File: src/routes/requests.js
 `GET /:id` skipped `isOwnerOrAdmin`, so any student could view another student's request.
fix: Added `isOwnerOrAdmin` check and returned `403` when unauthorized.

## Bug 5: Workflow allowed skipping status steps
File: src/utils/workflow.js
-`canTransition` used `next > current`, allowing requests to skip steps instead of moving one step at a time.
fix: Changed it to `next === current + 1`.

## Bug 6: Unresolved stats counted Closed requests
File: src/routes/requests.js
 `/stats/unresolved-by-category` only excluded `Resolved`, so `Closed` requests were counted as open.
fix: Changed `$match` to `{ status: { $nin: ['Resolved', 'Closed'] } }`.

## Bug 7: Error handler leaked stack traces and returned 500 for invalid IDs
File: src/middleware/errorHandler.js
Responses returned `err.stack` and raw 500 messages, and Mongoose `CastError`/`ValidationError` defaulted to `500`.
fix: Removed `stack`, hid 500 messages, and mapped `CastError`/`ValidationError` to `400` and `11000` to `409`.

## Warning 1 and only founf: Duplicate Mongoose schema index on email
File: src/models/User.js
`email` had both `unique: true` and `userSchema.index({ email: 1 }, { unique: true })`, causing a Mongoose warning.
fix: Removed the redundant `userSchema.index({ email: 1 }, { unique: true })` line.