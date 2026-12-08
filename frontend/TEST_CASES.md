# Frontend test cases (Vitest + React Testing Library)

What the automated unit and component tests in `frontend/src/__tests__/` cover. Every entry below is taken from the test files; update this file in the same PR whenever a test changes.

- **Runner:** Vitest in jsdom (`vitest.config.js`), with React Testing Library and user-event
- **Run:** `cd frontend && npm ci && npm test`. No backend is needed, because the API client (`src/agent`) is mocked.
- **Totals:** 2 files, 4 suites, 11 tests
- **Report:** JUnit XML at `test-results/unit-results.xml` (repo root)

## Shared setup

- **`ArticleList.test.jsx`:** mocks `../agent` with an empty `Articles` object and a `setPage` spy. It renders the component inside a Redux `Provider` (the app's real reducer) and a `MemoryRouter`. Each test article has tag `qa`, 0 favorites and author `qauser`.
- **`Auth.test.jsx`:** mocks `../agent` with `Auth.register`, `Auth.login` and `setToken` spies. It renders the component with the real reducer plus the app's `promiseMiddleware`, inside a `MemoryRouter`. Before each test it clears the mocks and silences `console.log`. API errors are simulated as `{ response: { body: { errors: { <field>: [<message>] } } } }`.

## Suite: ArticleList component (`src/__tests__/ArticleList.test.jsx`)

### [component] renders one preview per article
**Purpose:** the list renders every article it receives.
1. Render `ArticleList` with three articles (Article A, B, C) and `articlesCount: 3`.

**Expected:** there are exactly 3 level-1 headings, and "Article B" is in the document.

### [component] shows the loading state before articles arrive
**Purpose:** the list shows a loading message while `articles` is still undefined.
1. Render `ArticleList` with `articles: undefined`.

**Expected:** "Loading..." is shown.

### [component] shows the empty state when there are no articles
**Purpose:** an empty list shows the empty-state message.
1. Render `ArticleList` with `articles: []`.

**Expected:** "No articles are here... yet." is shown.

### [component] links each preview to its article page
**Purpose:** a preview links to its article by slug.
1. Render `ArticleList` with one article, slug `my-slug` and title "Linked Article".

**Expected:** the link named "Linked Article" has `href="/article/my-slug"`.

## Suite: ListErrors component (`src/__tests__/ArticleList.test.jsx`)

### [component] renders each field error
**Purpose:** each field error from the API is shown as "<field> <message>".
1. Render `ListErrors` with `{ email: ["can't be blank"], username: ['is taken'] }`.

**Expected:** "email can't be blank" and "username is taken" are both shown.

### [component] renders nothing when there are no errors
**Purpose:** the component renders no markup when there are no errors.
1. Render `ListErrors` with `errors={null}`.

**Expected:** the container is empty.

## Suite: Register form (`src/__tests__/Auth.test.jsx`)

The three TC-014 tests together automate manual case TC-014, "User registration form validates required fields".

### [TC-014] [unit] shows the error when the API rejects a blank email
**Purpose:** a blank-email error from the API is shown on the form.
1. Make `Auth.register` reject with `{ email: ["can't be blank"] }`.
2. Render `Register`.
3. Click **Sign up** with all fields empty.

**Expected:** "email can't be blank" appears.

### [TC-014] [unit] shows the error when the API rejects a blank password
**Purpose:** a blank-password error from the API is shown on the form.
1. Make `Auth.register` reject with `{ password: ["can't be blank"] }`.
2. Render `Register`.
3. Click **Sign up**.

**Expected:** "password can't be blank" appears.

### [TC-014] [unit] sends the typed values to the API
**Purpose:** the form sends what the user typed to the register API.
1. Make `Auth.register` reject with `{ email: ['has already been taken'] }`.
2. Render `Register`.
3. Type `qauser` in Username, `qa@example.com` in Email and `secret123` in Password.
4. Click **Sign up**.

**Expected:** `Auth.register` is called with `('qauser', 'qa@example.com', 'secret123')`.

### [unit] disables the submit button while the request is in progress
**Purpose:** the user can't submit twice while the request is pending.
1. Make `Auth.register` return a promise that never settles.
2. Render `Register` and click **Sign up**.

**Expected:** the **Sign up** button becomes disabled.

## Suite: Login form (`src/__tests__/Auth.test.jsx`)

### [unit] shows the error when credentials are rejected
**Purpose:** a login rejected by the API shows the error and sends the typed credentials.
1. Make `Auth.login` reject with `{ 'email or password': ['is invalid'] }`.
2. Render `Login`.
3. Type `wrong@example.com` in Email and `wrongpassword` in Password.
4. Click **Sign in**.

**Expected:** "email or password is invalid" appears, and `Auth.login` was called with `('wrong@example.com', 'wrongpassword')`.
