# Backend test cases (Jest)

What the automated unit tests in `backend/src/tests/` cover. Every entry below is taken from the test files; update this file in the same PR whenever a test changes.

- **Runner:** Jest with ts-jest (`jest.config.ts`, Nx preset), Node environment
- **Run:** `cd backend && npm ci && npx jest --config jest.config.ts --ci`. Use Node 20, as CI does. No database is needed: `src/tests/prisma-mock.ts` replaces the Prisma client with a deep mock (`jest-mock-extended`) and resets it before every test.
- **Totals:** 5 files, 5 suites, 26 tests plus 1 `test.todo`
- **Style:** each test is written Given / When / Then. "Mock" below means the Prisma call is stubbed to return the given value.

## Suite: AuthService (`src/tests/services/auth.service.test.ts`)

### createUser: should create new user
**Purpose:** a valid registration returns a user with a token.
1. Mock `user.create` to return user `RealWorld` / `realworld@me`.
2. Call `createUser({ username: 'RealWorld', email: 'realworld@me', password: '1234' })`.

**Expected:** resolves to an object with a `token` property.

### createUser: should throw an error when creating new user with empty username
1. Call `createUser` with username `' '` (whitespace only).

**Expected:** rejects (the expected error is `{ errors: { username: ["can't be blank"] } }`).

### createUser: should throw an error when creating new user with empty email
1. Call `createUser` with email `'  '`.

**Expected:** rejects (the expected error is `{ errors: { email: ["can't be blank"] } }`).

### createUser: should throw an error when creating new user with empty password
1. Call `createUser` with password `' '`.

**Expected:** rejects (the expected error is `{ errors: { password: ["can't be blank"] } }`).

### createUser: should throw an exception when creating a new user with already existing user on same username
1. Mock `user.findUnique` to return an existing user `RealWorld`.
2. Call `createUser` with the same username and email.

**Expected:** rejects (the expected error is `{ email: ['has already been taken'] }`).

### login: should return a token
1. Hash password `1234` with bcrypt and mock `user.findUnique` to return a user with that hash.
2. Call `login({ email: 'realworld@me', password: '1234' })`.

**Expected:** resolves to an object with a `token` property.

### login: should throw an error when the email is empty
1. Call `login` with email `' '`.

**Expected:** rejects (the expected error is `{ errors: { email: ["can't be blank"] } }`).

### login: should throw an error when the password is empty
1. Call `login` with password `' '`.

**Expected:** rejects (the expected error is `{ errors: { password: ["can't be blank"] } }`).

### login: should throw an error when no user is found
1. Mock `user.findUnique` to return `null`.
2. Call `login` with valid-looking credentials.

**Expected:** rejects (the expected error is `{ errors: { 'email or password': ['is invalid'] } }`).

### login: should throw an error if the password is wrong
1. Mock `user.findUnique` to return a user whose stored hash is for `4321`.
2. Call `login` with password `1234`.

**Expected:** rejects (the expected error is `{ errors: { 'email or password': ['is invalid'] } }`).

### getCurrentUser: should return a token
1. Mock `user.findUnique` to return user 123.
2. Call `getCurrentUser(123)`.

**Expected:** resolves to an object with a `token` property.

### updateUser: should return a token
1. Mock `user.update` to return user 123.
2. Call `updateUser({ username, email, password }, 123)`.

**Expected:** resolves to an object with a `token` property.

## Suite: ArticleService (`src/tests/services/article.service.test.ts`)

### deleteComment: should throw an error
**Purpose:** deleting a comment that doesn't exist, or isn't the user's, fails.
1. Mock `comment.findFirst` to return `null`.
2. Call `deleteComment(123, 456)`.

**Expected:** rejects.

### favoriteArticle: should return the favorited article
1. Mock `user.findUnique` to return user 123 and `article.update` to return article `How-to-train-your-dragon`.
2. Call `favoriteArticle('How-to-train-your-dragon', 123)`.

**Expected:** resolves to an object with a `favoritesCount` property.

### favoriteArticle: should throw an error if no user is found
1. Mock `user.findUnique` to return `null`.
2. Call `favoriteArticle('how-to-train-your-dragon', 123)`.

**Expected:** rejects.

### unfavoriteArticle: should return the unfavorited article
1. Mock `user.findUnique` to return user 123 and `article.update` to return the article.
2. Call `unfavoriteArticle('How-to-train-your-dragon', 123)`.

**Expected:** resolves to an object with a `favoritesCount` property.

### unfavoriteArticle: should throw an error if no user is found
1. Mock `user.findUnique` to return `null`.
2. Call `unfavoriteArticle(...)`.

**Expected:** rejects.

## Suite: ProfileService (`src/tests/services/profile.service.test.ts`)

### getProfile: should return a following property
1. Mock `user.findUnique` to return user `RealWorld` with `followedBy: []`.
2. Call `getProfile('RealWorld', 123)`.

**Expected:** resolves to an object with a `following` property.

### getProfile: should throw an error if no user is found
1. Mock `user.findUnique` to return `null`.
2. Call `getProfile('RealWorld', 123)`.

**Expected:** rejects.

### followUser: should return a following property
1. Mock `user.findUnique` to return the signed-in user and `user.update` to return `AnotherUser`.
2. Call `followUser('AnotherUser', 123)`.

**Expected:** resolves to an object with a `following` property.

### followUser: should throw an error if no user is found
1. Mock `user.findUnique` to return `null`.
2. Call `followUser('AnotherUser', 123)`.

**Expected:** rejects.

### unfollowUser: should return a following property
1. Mock `user.findUnique` to return the signed-in user and `user.update` to return `AnotherUser`.
2. Call `unfollowUser('AnotherUser', 123)`.

**Expected:** resolves to an object with a `following` property.

### unfollowUser: should throw an error if no user is found
1. Mock `user.findUnique` to return `null`.
2. Call `unfollowUser('AnotherUser', 123)`.

**Expected:** rejects.

## Suite: TagService (`src/tests/services/tag.service.test.ts`)

### getTags: should return a list of strings (todo, not implemented)
This entry is `test.todo`, so nothing runs. The test file notes that mocking `prisma.tag.groupBy` didn't work.

## Suite: ProfileUtils (`src/tests/utils/profile.utils.test.ts`)

### profileMapper: should return a profile
1. Map user `RealWorld` (bio "My happy life", `followedBy: []`) for viewer 123.

**Expected:** returns exactly `{ username: 'RealWorld', bio: 'My happy life', image: null, following: false }`.

### profileMapper: should return a profile followed by the user
1. Map the same user with `followedBy: [{ id: 123 }]` for viewer 123.

**Expected:** returns the same profile with `following: true`.

### profileMapper: should return a profile not followed by the user
1. Map the same user with `followedBy: [{ username: 'NotRealWorld' }]` for viewer 123.

**Expected:** returns the same profile with `following: false`.

## Not run by `jest.config.ts`

`backend/e2e/src/server/server.spec.ts` (`GET /` should return `{ message: 'Hello API' }`) is an Nx scaffold. It belongs to a separate `e2e` Nx project, needs a running API on `HOST:PORT`, and isn't run in CI.

## Known weaknesses in these tests

- **Expected errors aren't really checked.** Each "expected error" above is passed to `toThrow` as `String({...})`, which is `"[object Object]"`. So these tests only check that the call rejects, not which message it rejects with.
- **`deleteComment` isn't awaited.** Its `expect(...).rejects` isn't awaited or returned, so this test can pass even when the promise resolves.
