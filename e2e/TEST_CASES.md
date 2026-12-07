# E2E test cases (Playwright)

What the automated end-to-end tests in `e2e/tests/` cover. Every entry below is taken from the spec files; update this file in the same PR whenever a spec changes.

- **Runner:** Playwright Test, Chromium only (`playwright.config.js`)
- **Target:** the full app stack (`docker compose up`) at `BASE_URL`, default `http://localhost`
- **Totals:** 4 suites, 13 tests (TC-001 to TC-013)
- **Tags in test names:** `[smoke]` runs on every push and PR (CI smoke job, `--grep "\[smoke\]"`). The full set runs in the scheduled Nightly pipeline. `[regression]` and `[nightly]` describe the test's tier but no command filters on them.
- **IDs:** TC-001 to TC-013 match the GitHub Issues test-case tracker and the manual cases in `docs/test-cases/`.

## Shared setup (`tests/helpers.js`)

These helpers set up test data. They aren't test steps.

- **createUser:** `POST /api/users` with a unique username, a `qa+<id>@example.com` email and a fixed test password. Expects `201` and returns the user with its token.
- **createArticle:** `POST /api/articles` as that user (`Authorization: Token <jwt>`), with description "Created by a test" and body "Test article body". Expects `201`.
- **signInWithToken:** writes the user's JWT to `localStorage.jwt` before the page loads, which skips the login form.
- **loginThroughForm:** opens `/login`, fills Email and Password, then clicks **Sign in**.

Every test creates its own user, so tests don't share data. The API lists an article only when its author is a demo account or the viewer. For that reason, tests that read an article list sign in as the author.

## Suite: Authentication (`tests/auth.spec.js`)

### TC-001 [smoke] User can register a new account
**Purpose:** a new visitor can sign up through the UI and is signed in afterwards.
1. Generate a unique username, email and password.
2. Open `/register`.
3. Fill Username, Email and Password.
4. Click **Sign up**.

**Expected:** the URL is `/`, and the navigation bar shows the new username.

### TC-002 [smoke] User can log in with valid credentials
**Purpose:** an existing user can log in through the login form.
1. Create a user through the API.
2. Open `/login`, enter that user's email and password, and click **Sign in**.

**Expected:** the URL is `/`, and the navigation bar shows the username.

### TC-003 [regression] Login fails with invalid credentials
**Purpose:** wrong credentials are rejected, and the user stays signed out.
1. Open `/login`, enter `nobody@example.com` / `wrongpassword`, and click **Sign in**.

**Expected:** the `.error-messages` block is visible, the URL stays `/login`, and the navigation bar still shows **Sign in**.

### TC-004 [regression] User can log out
**Purpose:** a signed-in user can log out from Settings.
1. Create a user through the API and log in through the form.
2. Check that the navigation bar shows the username.
3. Click **Settings**.
4. Click **Or click here to logout.**

**Expected:** the navigation bar shows **Sign in** and no longer shows the username.

## Suite: Articles (`tests/articles.spec.js`)

### TC-005 [smoke] User can publish a new article
**Purpose:** a signed-in user can write and publish an article in the editor.
1. Create a user through the API and sign in with the token.
2. Open `/editor`.
3. Fill Article Title (unique), "What's this article about?" with "About testing", and the body with "Body of the article".
4. Click **Publish Article**.

**Expected:** the URL matches `/article/…`, an h1 with the title is visible, and the body text "Body of the article" is visible.

### TC-006 [regression] User can edit an existing article
**Purpose:** the author can change the title of a published article.
1. Create a user and an article through the API, then sign in with the token.
2. Open `/article/<slug>` and click **Edit Article**.
3. Check that the Article Title field holds the current title.
4. Replace the title with a new unique title and click **Publish Article**.

**Expected:** an h1 with the new title is visible.

### TC-007 [regression] User can delete an article
**Purpose:** the author can delete their article.
1. Create a user and an article through the API, then sign in with the token.
2. Open `/article/<slug>` and click **Delete Article**.
3. Check that the URL is `/`.
4. Open the user's profile `/@<username>`.

**Expected:** the profile shows "No articles are here... yet."

### TC-008 [regression] User can favorite an article
**Purpose:** clicking the heart on a feed preview adds a favorite.
1. Create a user and an article through the API, then sign in with the token.
2. Open `/` and click **Global Feed**.
3. Find the preview for the article and check that its favorite button reads `0`.
4. Click the favorite button.

**Expected:** the favorite button reads `1`.

### TC-009 [nightly] [e2e] Global feed loads and displays articles
**Purpose:** the Global Feed lists published articles.
1. Create a user and an article through the API, then sign in with the token.
2. Open `/` and click **Global Feed**.

**Expected:** a preview with the article's title is visible, and the feed shows at least 1 preview.

## Suite: Comments (`tests/comments.spec.js`)

### TC-010 [regression] User can post a comment on an article
**Purpose:** a signed-in user can comment on an article.
1. Create a user and an article through the API, then sign in with the token.
2. Open `/article/<slug>`.
3. Type a unique comment in "Write a comment..." and click **Post Comment**.

**Expected:** a comment card with the text is visible and shows the user's username.

### TC-011 [regression] User can delete their own comment
**Purpose:** the comment's author can delete it.
1. Create a user and an article through the API, then sign in with the token.
2. Open `/article/<slug>`, post a unique comment, and check that its card is visible.
3. Click the delete icon (`.mod-options i`) on that card.

**Expected:** no card with that comment text remains.

## Suite: Profile (`tests/profile.spec.js`)

### TC-012 [regression] User can update their profile settings
**Purpose:** a user can change their bio in Settings, and the profile page shows it.
1. Create a user through the API and sign in with the token.
2. Open `/settings` and check that the Username field shows the username.
3. Fill "Short bio about you" with a unique bio and click **Update Settings**.
4. Check that the URL is `/`.
5. Open `/@<username>`.

**Expected:** the new bio text is visible on the profile.

### TC-013 [nightly] [e2e] User profile page displays correct article count
**Purpose:** a profile lists exactly the user's own articles.
1. Create a user and two articles through the API, then sign in with the token.
2. Open `/@<username>`.

**Expected:** exactly 2 article previews are shown, and both titles are visible.

## BDD scenarios (`features/*.feature`, Cucumber)

`features/` restates TC-001 to TC-013 as Gherkin scenarios (auth, articles, comments, profile) with step definitions in `features/step_definitions/`. Run them with `npm run test:bdd`. The steps and expected results match the Playwright tests above, with one difference: the TC-003 scenario doesn't check the `/login` URL. **No CI workflow runs the BDD suite yet**, so it has no pass/fail record.

## Not covered by automation yet

TC-015 to TC-029 in `docs/test-cases/` have no automated test yet (status: Not started). TC-014 is automated at unit level only; see `frontend/TEST_CASES.md`. The full traceability table is in `docs/test-cases/README.md`.
