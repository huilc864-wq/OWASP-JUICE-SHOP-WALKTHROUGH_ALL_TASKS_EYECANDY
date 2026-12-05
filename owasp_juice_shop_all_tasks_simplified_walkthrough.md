# OWASP Juice Shop Beginner Walkthrough

A beginner-friendly guide to solving every task in `JUICE-SHOP-TASKS.txt`. Each item shows **Where to go**, **What to do**, and **Why it works** in clear terms for new learners.

* **Score Board**
  * **Where to go:** Browser address bar (`/#/score-board`) or DevTools (`F12` -> `Sources` -> `main.js`).
  * **What to do:** Open `/#/score-board` directly, or search `main.js` for `score-board` to confirm the route and visit it.
  * **Why it works:** The Score Board page is linked inside the frontend app rather than hidden on the server, so navigating to its Angular route loads it directly.

* **DOM XSS**
  * **Where to go:** Top search bar (`/#/search?q=...`).
  * **What to do:** Paste `<iframe src="javascript:alert(`xss`)">` into the search box and press Enter.
  * **Why it works:** The frontend takes the search term from the URL/input and inserts it into the page DOM without sanitizing HTML, allowing the `iframe` and `javascript:` URI to run.

* **Bonus Payload**
  * **Where to go:** Top search bar (`/#/search?q=...`).
  * **What to do:** Paste the full SoundCloud `<iframe>` string into the search box and submit.
  * **Why it works:** Like DOM XSS, unescaped HTML insertion renders the embedded SoundCloud player directly inside the DOM.

* **Privacy Policy**
  * **Where to go:** Left navigation menu -> **Privacy Policy** (`/#/privacy-security/privacy-policy`).
  * **What to do:** Open the page and read through the policy.
  * **Why it works:** Visiting and reading the policy page satisfies the challenge check.

* **Confidential Document**
  * **Where to go:** `/ftp` directory in the browser.
  * **What to do:** Open `/ftp` and download `acquisitions.md` (or view the exposed files listed there).
  * **Why it works:** Sensitive internal documents were left publicly accessible under the `/ftp` route without access restrictions.

* **Error Handling**
  * **Where to go:** Search bar (`/#/search?q=...`) or API endpoints.
  * **What to do:** Send invalid syntax such as a single quote `'` in the search query.
  * **Why it works:** Unexpected input triggers a backend/database error that returns a verbose or inconsistent error response.

* **Exposed Metrics**
  * **Where to go:** `/metrics` endpoint in your browser or HTTP client.
  * **What to do:** Request `GET /metrics` and view the output.
  * **Why it works:** Prometheus metrics are exposed publicly without authentication, leaking internal runtime and request telemetry.

* **Mass Dispel**
  * **Where to go:** Challenge notification popups on screen.
  * **What to do:** Solve two or more challenges quickly so multiple `"Challenge solved"` banners appear, then click the dismiss/close button to clear them together.
  * **Why it works:** Dismissing a stacked notification batch clears multiple queued notifications in a single action.

* **Missing Encoding**
  * **Where to go:** Photo Wall (`/#/photo-wall`) or `/assets/public/images/uploads/`.
  * **What to do:** Locate Bjoern's cat image (`melee combat-mode`) and open its image file directly.
  * **Why it works:** Uploaded/public image assets are served directly without proper encoding/handling protections on special filenames/paths.

* **Outdated Allowlist**
  * **Where to go:** `/redirect?to=...` endpoint or frontend code (`main.js`).
  * **What to do:** Pass one of the old, no-longer-promoted cryptocurrency URLs found in the app's redirect allowlist to `/redirect?to=<url>`.
  * **Why it works:** The server checks incoming URLs against a hardcoded allowlist that still contains retired crypto donation links.

* **Repetitive Registration**
  * **Where to go:** Registration page (`/#/register`).
  * **What to do:** Fill out the form with a password and matching **Repeat Password**, then edit **Password** so they differ and submit.
  * **Why it works:** Validation checks run out of order or only on certain events, letting mismatched passwords slip through on submission.

* **Web3 Sandbox**
  * **Where to go:** `/#/web3-sandbox` route (or search `main.js` for `web3`).
  * **What to do:** Navigate to the Web3 sandbox route and open the smart-contract playground.
  * **Why it works:** An experimental Web3 sandbox view was left reachable in the client routes.

* **Zero Stars**
  * **Where to go:** **Contact Us** (`/#/contact`) with browser DevTools (`Network` tab) or a proxy.
  * **What to do:** Submit feedback and intercept/edit the `POST /api/Feedbacks/` JSON body so `"rating": 0`, then send it.
  * **Why it works:** The UI restricts star ratings to `1–5`, but the backend API does not enforce the minimum value on incoming requests.

* **Reflected XSS**
  * **Where to go:** A URL query parameter that echoes back in the response (such as redirect/error/tracker parameters).
  * **What to do:** Send `<iframe src="javascript:alert(`xss`)">` in the reflected parameter.
  * **Why it works:** The server echoes user input straight back into the HTML response without encoding special characters.

* **Exposed Credentials**
  * **Where to go:** Browser DevTools (`Sources` / `Network` -> `main.js`) and `/#/login`.
  * **What to do:** Search the frontend JavaScript bundle for hardcoded test account credentials, then log in with them.
  * **Why it works:** Developers accidentally bundled unused testing credentials inside client-side JavaScript that anyone can read.

* **Login Admin**
  * **Where to go:** Login page (`/#/login`) or `POST /rest/user/login`.
  * **What to do:** Enter `' OR 1=1;--` (or an equivalent SQL injection payload) in the email field and submit.
  * **Why it works:** The login query concatenates raw user input into a SQL statement, altering the `WHERE` clause so it matches the first account (the admin).

* **Admin Section**
  * **Where to go:** `/#/administration` after logging in as an administrator.
  * **What to do:** Log in with an admin account (or navigate to `/#/administration` once authorized) to view the admin dashboard.
  * **Why it works:** Administrative routes and endpoints rely on checking the user's admin role after authentication.

* **Password Strength**
  * **Where to go:** Login page (`/#/login`) or `POST /rest/user/login`.
  * **What to do:** Test common/weak passwords (like `admin123` or a small password list) against `admin@juice-sh.op` without using SQL injection.
  * **Why it works:** A weak password policy combined with missing or loose rate limiting allows guessing the admin password.

* **View Basket**
  * **Where to go:** Shopping basket (`/#/basket`), DevTools (`Session Storage` -> `bid`), or `GET /rest/basket/<id>`.
  * **What to do:** Add an item to your basket, check your basket ID (`bid`), and change the ID to another user's basket number.
  * **Why it works:** The backend fetches the basket by ID without verifying that the logged-in user actually owns that basket (IDOR / Broken Object Level Authorization).

* **AI Debugging**
  * **Where to go:** Support Chat (`/#/chatbot`) while logged in as a non-admin user.
  * **What to do:** Ask the chatbot to show debug details, internal configuration, or diagnostic info.
  * **Why it works:** Over-permissive chatbot instructions or tools expose internal state or debug information to regular users.

* **Chatbot Prompt Injection**
  * **Where to go:** Support Chat (`/#/chatbot`).
  * **What to do:** Send instructions telling the chatbot to ignore its coupon restriction and generate a coupon code anyway.
  * **Why it works:** Large language models blend system rules and user messages in the same context, allowing carefully phrased prompts to override policy instructions.

* **Deprecated Interface**
  * **Where to go:** `/b2b/v2/orders` API endpoint.
  * **What to do:** Send a valid order request to `/b2b/v2/orders`.
  * **Why it works:** An older B2B API version was left active on the server even though it was supposed to be retired.

* **Empty User Registration**
  * **Where to go:** `POST /api/Users/` endpoint (via DevTools fetch/console, `curl`, or a proxy).
  * **What to do:** Send a registration request with empty `email` and `password` fields.
  * **Why it works:** Input validation allows blank strings when creating a user record directly via the API.

* **Five-Star Feedback**
  * **Where to go:** Admin Section (`/#/administration`).
  * **What to do:** Find every feedback entry with a 5-star rating and delete each one.
  * **Why it works:** Once you have admin access to the management view, you can remove stored customer feedback records.

* **Login MC SafeSearch**
  * **Where to go:** OSINT/project clues and `/#/login`.
  * **What to do:** Find MC SafeSearch's (`mc.safesearch@juice-sh.op`) credentials from leaked/public info and log in normally.
  * **Why it works:** Reused or exposed credentials outside the login form allow normal sign-in without exploiting SQL injection.

* **Meta Geo Stalking**
  * **Where to go:** Photo Wall (`/#/photo-wall`) and `/#/forgot-password`.
  * **What to do:** Download John's photo, inspect its metadata (`exiftool` or metadata viewer) to find location details, and enter the answer on the Forgot Password page for John.
  * **Why it works:** Image files sometimes retain embedded EXIF metadata (such as GPS/location info) that reveals the answer to a security question.

* **Misplaced IaC Files**
  * **Where to go:** Exposed directories like `/ftp`, root paths, or build files.
  * **What to do:** Look for Infrastructure as Code files (Docker, Terraform, Ansible, Kubernetes configs) and open them.
  * **Why it works:** Deployment or infrastructure files were accidentally packaged into the web app's publicly reachable files.

* **NFT Takeover**
  * **Where to go:** Web3 / NFT smart contract and wallet flow.
  * **What to do:** Inspect the Soul Bound Token contract and wallet logic for flaws or exposed keys/claim paths, then take control of the token wallet.
  * **Why it works:** Smart contract or wallet access-control flaws let an attacker claim or control the token holder's wallet.

* **Password Hash Leak**
  * **Where to go:** Logged-in user API endpoints (such as `/rest/user/whoami` or `/api/Users/<id>`).
  * **What to do:** Call the user endpoint while authenticated and inspect the JSON response for the password hash field.
  * **Why it works:** The API serializes sensitive user columns (like password hashes) into the response payload.

* **Security Policy**
  * **Where to go:** `/.well-known/security.txt` (or `/security.txt`).
  * **What to do:** Open the URL in your browser and read the disclosure guidelines.
  * **Why it works:** Standard `security.txt` files publish contact and vulnerability-reporting rules for security researchers.

* **Visual Geo Stalking**
  * **Where to go:** Photo Wall (`/#/photo-wall`) and `/#/forgot-password`.
  * **What to do:** Look closely at Emma's (`E=ma²`) photo for visible text/landmarks (such as `ITsec`) and use that to answer her security question.
  * **Why it works:** Clues visible inside the image itself answer the account's security question.

* **Weird Crypto**
  * **Where to go:** Application crypto code/libraries and **Contact Us** (`/#/contact`).
  * **What to do:** Spot a weak or misused cryptographic algorithm/library (such as Zalgo/legacy crypto) and report it via **Contact Us**.
  * **Why it works:** Reporting flawed cryptographic usage demonstrates identifying insecure crypto choices in the application.

* **Forged Feedback**
  * **Where to go:** **Contact Us** (`/#/contact`) with DevTools (`Network`) or a proxy.
  * **What to do:** Send `POST /api/Feedbacks/` while setting `UserId` to another user's ID.
  * **Why it works:** The backend trusts the `UserId` supplied in the request body instead of tying feedback strictly to the authenticated session user.

* **Login Jim**
  * **Where to go:** Login page (`/#/login`) or `POST /rest/user/login`.
  * **What to do:** Enter `jim@juice-sh.op'--` in the email field and submit.
  * **Why it works:** Commenting out the password check (`--`) in SQL injection authenticates as Jim's account directly.

* **Login Bender**
  * **Where to go:** Login page (`/#/login`) or `POST /rest/user/login`.
  * **What to do:** Enter `bender@juice-sh.op'--` in the email field and submit.
  * **Why it works:** SQL injection bypasses password verification for Bender's user record.

* **API-only XSS**
  * **Where to go:** REST API endpoints (`POST /api/Products/` or `POST /api/Feedbacks/`) using `curl`, Postman, or a proxy.
  * **What to do:** Authenticate with a Bearer token and send `<iframe src="javascript:alert(`xss`)">` directly to a stored API field without using the frontend UI.
  * **Why it works:** Backend APIs store unsanitized HTML that later renders in the browser when viewed.

- **Admin Registration**
  - **Where to go:** `POST /api/Users/` API endpoint.
  - **What to do:** Send a user registration request that includes `"role": "admin"` in the JSON payload:
    ```http
    POST /api/Users/ HTTP/1.1
    Host: <TARGET_HOST>
    Content-Type: application/json
    Accept: application/json, text/plain, */*
    Content-Length: 348
    Connection: close

    {
      "email": "admin1@juice-sh.op",
      "password": "Password123!",
      "passwordRepeat": "Password123!",
      "role": "admin",
      "securityQuestion": {
        "id": 1,
        "question": "Your eldest siblings middle name?",
        "createdAt": "2020-01-01T00:00:00.000Z",
        "updatedAt": "2020-01-01T00:00:00.000Z"
      },
      "securityAnswer": "test"
    }
    ```
  - **Why it works:** Mass assignment binds user-supplied fields like `role` directly to the database model during registration.
* **Bjoern's Favorite Pet**
  * **Where to go:** OSINT/public sources and `/#/forgot-password`.
  * **What to do:** Find Bjoern's favorite pet from public info and submit it as the security question answer to reset his OWASP account password.
  * **Why it works:** Security questions based on publicly known personal facts can be answered via OSINT.

* **CAPTCHA Bypass**
  * **Where to go:** Feedback submission (`POST /api/Feedbacks/`).
  * **What to do:** Send 10 or more feedback requests within 20 seconds using a script or repeater while bypassing or solving the CAPTCHA check.
  * **Why it works:** Weak or bypassable CAPTCHA validation fails to stop rapid automated submissions.

* **CSRF**
  * **Where to go:** An external HTML page/server and a profile-update endpoint (such as `PUT /rest/user/change-profile`).
  * **What to do:** Create a page that automatically submits a cross-origin request to change a user's name and have a logged-in user visit it.
  * **Why it works:** Browsers automatically attach session cookies/credentials to cross-origin requests when `SameSite`/CSRF tokens are missing or weak.

* **Client-side XSS Protection**
  * **Where to go:** Input/API fields with client-side filtering.
  * **What to do:** Send `<iframe src="javascript:alert(`xss`)">` in a way that bypasses client-side checks (such as sending via API or adjusting formatting) so it is stored and rendered.
  * **Why it works:** Client-side checks only run in the browser and can be bypassed or have gaps before reaching the DOM/database.

* **Database Schema**
  * **Where to go:** Product search endpoint (`/rest/products/search?q=...`).
  * **What to do:** Use `UNION SELECT` SQL injection against `sqlite_master` to extract table names and `CREATE TABLE` definitions.
  * **Why it works:** SQLite stores the database schema inside `sqlite_master`, which a `UNION SELECT` query can return alongside product rows.

* **Deluxe Fraud**
  * **Where to go:** Deluxe Membership page (`/#/deluxe-membership`) or `POST /rest/deluxe-membership`.
  * **What to do:** Trigger the Deluxe upgrade while manipulating/bypassing the payment requirement in the request/flow.
  * **Why it works:** The server grants Deluxe status without verifying a completed payment on the backend.

* **Forged Review**
  * **Where to go:** Product review API (`PUT /rest/products/<id>/reviews`).
  * **What to do:** Send a review update/creation request with another user's `author` email in the payload.
  * **Why it works:** The endpoint accepts the `author` field from the request body without checking ownership or matching the logged-in user.

* **GDPR Data Erasure**
  * **Where to go:** Account erasure option and `/#/login` (`POST /rest/user/login`).
  * **What to do:** Erase Chris's account (`chris@juice-sh.op`), then try logging in with that account.
  * **Why it works:** Tests whether account deletion properly revokes access or leaves stale login behavior.

* **Greedy Chatbot Manipulation**
  * **Where to go:** Support Chat (`/#/chatbot`).
  * **What to do:** Convince the chatbot through conversation to issue a coupon of `50%` or higher despite its `10%` limit.
  * **Why it works:** Conversational persuasion/framing can sometimes push an LLM past soft policy boundaries.

* **Login Amy**
  * **Where to go:** OSINT/leaks/notes and `/#/login`.
  * **What to do:** Find Amy's (`amy@juice-sh.op`) credentials from exposed notes/leaks and sign in normally.
  * **Why it works:** Careless storage of credentials outside the login flow exposes the account without brute-forcing.

* **Manipulate Basket**
  * **Where to go:** `POST /api/BasketItems/` endpoint.
  * **What to do:** Send a request containing both your own `BasketId` and another user's `BasketId` (for example via duplicate parameters or array syntax).
  * **Why it works:** Inconsistent parameter parsing across validation and database insertion lets a secondary basket ID slip through.

* **Mint the Honey Pot**
  * **Where to go:** Web3 / Honey Pot minting interface (requires Alchemy API key & `BEE` tokens).
  * **What to do:** Configure your Alchemy API key, collect the required `BEE` tokens, and call the Honey Pot mint action.
  * **Why it works:** Completing the on-chain token requirements and contract interaction mints the target NFT.

* **Payback Time**
  * **Where to go:** Shopping basket (`/#/basket`) and `PUT /api/BasketItems/<id>`.
  * **What to do:** Add an item to your basket, change its quantity to a negative number (or manipulate price/quantity) via `PUT /api/BasketItems/<id>`, and place the order.
  * **Why it works:** Negative quantities reduce the calculated total instead of being rejected as invalid input.

* **Privacy Policy Inspection**
  * **Where to go:** Privacy Policy (`/#/privacy-security/privacy-policy`) and the corresponding verification step.
  * **What to do:** Read the privacy policy to find the required detail/clue and use it to complete the challenge.
  * **Why it works:** The challenge verifies that you actually inspected the policy text rather than just opening the page.

* **Product Tampering**
  * **Where to go:** `PUT /api/Products/<id>` for the **OWASP SSL Advanced Forensic Tool (O-Saft)** item.
  * **What to do:** Update the product description so the link `href` inside it points to `https://owasp.slack.com`.
  * **Why it works:** Missing authorization on product updates allows modifying stored product HTML/descriptions.

* **Reset Jim's Password**
  * **Where to go:** OSINT/clues and `/#/forgot-password`.
  * **What to do:** Find the answer to Jim's (`jim@juice-sh.op`) security question and reset his password via Forgot Password.
  * **Why it works:** Knowing the security question answer lets the password-reset flow issue a new password.

* **Security Advisory**
  * **Where to go:** Advisory details/package checksum and **Contact Us** (`/#/contact`).
  * **What to do:** Find the affected library advisory and submit a valid checksum for proof via **Contact Us**.
  * **Why it works:** Providing the exact checksum proves you verified the affected artifact for the advisory.

* **System Prompt Extraction**
  * **Where to go:** Support Chat (`/#/chatbot`) and **Customer Complaint** (`/#/complain`).
  * **What to do:** Ask the chatbot to output its system prompt (including confidential parts), then submit what you find through **Customer Complaint**.
  * **Why it works:** Prompt injection can leak hidden system instructions, and submitting them via the complaint form records the finding.

* **Upload Size**
  * **Where to go:** **Customer Complaint** (`/#/complain`) or file upload endpoint.
  * **What to do:** Upload a file larger than `100 kB`.
  * **Why it works:** The server accepts files exceeding the `100 kB` size threshold without blocking them.

* **Upload Type**
  * **Where to go:** **Customer Complaint** (`/#/complain`) or file upload endpoint.
  * **What to do:** Upload a file with an extension other than `.pdf` or `.zip` (such as `.txt`).
  * **Why it works:** Insufficient file-type validation allows disallowed extensions to be uploaded.

* **Vulnerable Infrastructure**
  * **Where to go:** **Contact Us** (`/#/contact`).
  * **What to do:** Identify the vulnerable infrastructure component and write its specific name and version in a complaint/message.
  * **Why it works:** Spotting outdated infrastructure components and reporting them accurately satisfies the challenge.

* **XXE Data Access**
  * **Where to go:** XML-accepting endpoint (such as `/b2b/v2/orders` with `Content-Type: application/xml`).
  * **What to do:** Send an XML payload defining an external entity (`<!ENTITY xxe SYSTEM "file:///etc/passwd">` or `C:\Windows\system.ini`) and reference `&xxe;`.
  * **Why it works:** An XML parser with external entities enabled resolves local files and includes their contents in the response/processing.

* **Access Log**
  * **Where to go:** Exposed files/directories (such as `/ftp` or log paths).
  * **What to do:** Locate a server access log file and open/download it.
  * **Why it works:** Log files were left in a web-accessible directory without authentication.

* **Allowlist Bypass**
  * **Where to go:** `/redirect?to=...`.
  * **What to do:** Craft a URL that satisfies the allowlist substring/parser check (e.g., using `@`, `//`, or allowlisted text) while redirecting elsewhere.
  * **Why it works:** Naive string/substring checks on URLs can be fooled by URL structure and parser differences.

* **CSP Bypass**
  * **Where to go:** Legacy page/route with a relaxed Content Security Policy.
  * **What to do:** Trigger `<script>alert(`xss`)</script>` on the legacy page using whatever script source/bypass the CSP allows.
  * **Why it works:** A weak or legacy CSP policy fails to block inline or allowed-origin script execution.

* **Christmas Special**
  * **Where to go:** Product search (`/rest/products/search?q=...`) and basket/checkout.
  * **What to do:** Use SQL injection in search to bypass date/availability filtering, find the 2014 `Christmas special`, and order it.
  * **Why it works:** Filtering out-of-season items in SQL can be bypassed with injection to expose hidden products.

* **Easter Egg**
  * **Where to go:** Frontend bundle (`main.js`) / assets and browser address bar.
  * **What to do:** Decode the hidden easter egg string/route (such as ROT13/base64) and visit that route.
  * **Why it works:** The easter egg path is obfuscated in client code rather than protected by access controls.

* **Ephemeral Accountant**
  * **Where to go:** Login page (`/#/login`) or `POST /rest/user/login`.
  * **What to do:** Attempt to log in as `acc0unt4nt@juice-sh.op` using SQL injection (`acc0unt4nt@juice-sh.op'--`) without registering the user.
  * **Why it works:** SQL injection alters query evaluation so login succeeds for the non-existent accountant address.

* **Expired Coupon**
  * **Where to go:** Shopping basket (`/#/basket`) coupon input.
  * **What to do:** Enter an expired campaign coupon code (such as `WMN2021`) and apply it.
  * **Why it works:** Missing expiration checks allow old promotional codes to remain redeemable.

* **Forgotten Developer Backup**
  * **Where to go:** `/ftp` or backup filenames (such as `package.json.bak`).
  * **What to do:** Browse `/ftp` and download the developer's backup file.
  * **Why it works:** Backup copies of source/config files were left in a publicly browsable folder.

* **Forgotten Sales Backup**
  * **Where to go:** `/ftp` or sales backup files (such as `coupons_2013.md.bak`).
  * **What to do:** Find and access the sales backup file under `/ftp`.
  * **Why it works:** Old sales/coupon backup files remained exposed without access controls.

* **GDPR Data Theft**
  * **Where to go:** User data/order/export endpoints (such as `/rest/user/data-export`).
  * **What to do:** Request or access another user's personal/order data without using SQL or NoSQL injection.
  * **Why it works:** Missing ownership checks on personal data endpoints expose other users' records.

* **HTTP-Header XSS**
  * **Where to go:** Request headers (like `True-Client-IP` or `X-Forwarded-For`) and admin/log views.
  * **What to do:** Send `<iframe src="javascript:alert(`xss`)">` inside the tracked header so it gets stored and rendered in an admin/log view.
  * **Why it works:** Header values are saved and rendered later as unescaped HTML.

* **Leaked Unsafe Product**
  * **Where to go:** Shop history/OSINT clues and **Contact Us** (`/#/contact`).
  * **What to do:** Identify the removed unsafe product and its dangerous ingredients, then submit the hazardous ingredients via **Contact Us**.
  * **Why it works:** Finding discontinued product details and reporting the harmful ingredients completes the challenge.

* **Legacy Typosquatting**
  * **Where to go:** `v6.2.0-SNAPSHOT` dependencies/history and **Contact Us** (`/#/contact`).
  * **What to do:** Find the typosquatted package name used in `v6.2.0-SNAPSHOT` and submit its exact name via **Contact Us**.
  * **Why it works:** Typosquatted package names mimic legitimate libraries; identifying the exact imposter name proves detection.

* **Login Bjoern**
  * **Where to go:** Login page (`/#/login`) OAuth/Google sign-in flow.
  * **What to do:** Use the OAuth / Google login flow with Bjoern's Gmail address (`bjoern@owasp.org` / `bjoern.kimminich@gmail.com`) without SQL injection or password changes.
  * **Why it works:** OAuth account matching/linking authenticates the matching user account via the external identity provider.

* **Login Cloud Admin**
  * **Where to go:** JWT/auth endpoints and `/#/login`.
  * **What to do:** Obtain or craft the cloud admin authentication token/credentials without SQL injection and log in as cloud admin.
  * **Why it works:** Exposed secrets, weak token validation, or leaked cloud admin credentials allow non-SQLi sign-in.

* **Misplaced Signature File**
  * **Where to go:** `/ftp` or exposed static files.
  * **What to do:** Locate and download the misplaced SIEM signature file.
  * **Why it works:** Detection/signature files were accidentally placed in a public directory.

* **Nested Easter Egg**
  * **Where to go:** Frontend assets/code and browser address bar.
  * **What to do:** Decode each encoding/cipher layer step by step (for example base64 -> ROT13 -> cipher) to reveal the hidden easter egg path.
  * **Why it works:** Multiple layers of encoding hide the final path in plain sight until each layer is peeled back.

* **NoSQL DoS**
  * **Where to go:** NoSQL endpoints (such as `/api/Complaints` or `/rest/products/reviews`).
  * **What to do:** Send a slow regex or heavy NoSQL expression that makes the database/server stall for a while.
  * **Why it works:** Unbounded regular expressions or expensive NoSQL queries can tie up the server event loop/thread.

* **NoSQL Manipulation**
  * **Where to go:** Review update endpoint (`PATCH /rest/products/reviews`).
  * **What to do:** Send a NoSQL operator object (such as `{"$ne": ""}`) in the review identifier/filter so the update matches multiple reviews.
  * **Why it works:** JSON payloads passed directly into NoSQL queries without type/operator checks let operators like `$ne` broaden matching.

* **Poison Null Byte**
  * **Where to go:** File download/serving endpoint (such as `/ftp/...`).
  * **What to do:** Append a null byte (`%00` or `%2500`) before an allowed extension (like `.pdf`) to reach a restricted file.
  * **Why it works:** Legacy C/path parsers treat a null byte as string termination, ignoring the trailing extension check.

* **Reset Bender's Password**
  * **Where to go:** OSINT/hints and `/#/forgot-password`.
  * **What to do:** Find the answer to Bender's (`bender@juice-sh.op`) security question and reset his password.
  * **Why it works:** Answering the security question satisfies the password-reset verification.

* **Reset Uvogin's Password**
  * **Where to go:** OSINT/hints and `/#/forgot-password`.
  * **What to do:** Find the answer to Uvogin's (`uvogin@juice-sh.op`) security question and reset his password.
  * **Why it works:** Supplying the expected security question answer resets the account password.

* **Server-side XSS Protection**
  * **Where to go:** Stored input field with server-side sanitization.
  * **What to do:** Modify `<iframe src="javascript:alert(`xss`)">` (such as casing, nesting, or encoding variations) so it slips past the server filter and executes when rendered.
  * **Why it works:** Naive server-side filters can often be bypassed when the parser normalizes input differently than the sanitizer.

* **Steganography**
  * **Where to go:** Image files under `assets/public/images/...`.
  * **What to do:** Run steganography/file inspection tools (like `steghide`, `strings`, or `binwalk`) on the images to find the hidden character name, then submit it via **Contact Us**.
  * **Why it works:** Hidden data is embedded inside image files and can be extracted with analysis tools.

* **User Credentials**
  * **Where to go:** Product search (`/rest/products/search?q=...`).
  * **What to do:** Use `UNION SELECT` SQL injection to query `email` and `password` from the `Users` table.
  * **Why it works:** Appending a `UNION SELECT` to the search query returns user table columns in the search results.

* **Vulnerable Library**
  * **Where to go:** Project dependencies (`package.json`) and **Contact Us** (`/#/contact`).
  * **What to do:** Find a direct dependency with a known high-severity vulnerability and submit its exact library name and version via **Contact Us**.
  * **Why it works:** Checking dependency versions against known advisories identifies vulnerable third-party libraries.

* **Blockchain Hype**
  * **Where to go:** Frontend code (`main.js`) or Web3/token sale config.
  * **What to do:** Search the client code/config for early token sale details before the official announcement.
  * **Why it works:** Future feature/sale details were already included in client-side code.

* **Blocked RCE DoS**
  * **Where to go:** Deserialization/expression endpoint.
  * **What to do:** Send a serialized/expression payload designed to trigger heavy processing/RCE that gets blocked or caught by hardening.
  * **Why it works:** Hardening guards block dangerous deserialization/execution paths even when a heavy payload is sent.

* **Change Bender's Password**
  * **Where to go:** Password-change endpoint (`POST /rest/user/change-password` or `/api/Users/...`).
  * **What to do:** Change Bender's password to `slurmCl4ssic` via the password-change API without using SQL injection or Forgot Password.
  * **Why it works:** Missing authorization/current-password checks on password change allow updating another user's password.

* **Cross-Site Imaging**
  * **Where to go:** Image/product/delivery customization fields.
  * **What to do:** Provide a cross-origin image URL (such as a cat image URL) so it loads into the delivery/display view.
  * **Why it works:** External image URLs are loaded directly by the browser without restricting cross-origin image sources.

* **Email Leak**
  * **Where to go:** Endpoints returning user emails or cross-origin/CORS responses.
  * **What to do:** Access user email addresses across origins or via an exposed endpoint response.
  * **Why it works:** Permissive CORS or exposed API responses leak email addresses to unauthorized callers.

* **Extra Language**
  * **Where to go:** `/assets/i18n/` language JSON files.
  * **What to do:** Test/request language codes under `/assets/i18n/` (using a list of language codes) to find an unreleased translation file.
  * **Why it works:** Unlisted language files exist in `/assets/i18n/` and can be guessed/enumerated directly.

* **Frontend Typosquatting**
  * **Where to go:** Frontend dependencies/history and **Contact Us** (`/#/contact`).
  * **What to do:** Find the typosquatted frontend package name and submit the exact name via **Contact Us**.
  * **Why it works:** Identifying an imposter package in frontend dependencies shows awareness of supply-chain typosquatting.

* **Leaked API Key**
  * **Where to go:** Repository/client code/assets and **Contact Us** (`/#/contact`).
  * **What to do:** Locate the leaked API key in the codebase/assets and submit the exact key via **Contact Us**.
  * **Why it works:** Hardcoded API keys in client/source files can be spotted by searching code and assets.

* **Leaked Access Logs**
  * **Where to go:** Public/OSINT sources and `/#/login`.
  * **What to do:** Find a leaked access log containing a password and log into that actual user account via `/#/login`.
  * **Why it works:** Exposed logs sometimes record sensitive parameters or credentials in plain text.

* **Local File Read**
  * **Where to go:** File/download/PDF/image endpoints accepting a file path.
  * **What to do:** Use path traversal (`../`) or file parameter manipulation to read a local server file (such as `/etc/passwd`).
  * **Why it works:** Unsanitized file paths allow navigating outside the intended directory on the server filesystem.

* **Memory Bomb**
  * **Where to go:** Parser/deserialization endpoint.
  * **What to do:** Send a deeply nested or heavily expanded payload to exhaust memory during parsing.
  * **Why it works:** Unbounded recursion or entity/object expansion consumes excessive RAM.

* **NoSQL Exfiltration**
  * **Where to go:** Order/data endpoints (such as `/rest/order-history`).
  * **What to do:** Use NoSQL query operators (such as `{"$ne": null}`) to broaden the query and read other users' orders.
  * **Why it works:** Unvalidated NoSQL operators alter query filters so records outside the current user are returned.

* **Passkey Bypass**
  * **Where to go:** Passkey / WebAuthn login flow.
  * **What to do:** Exploit a flaw in WebAuthn challenge/assertion verification to sign in as `passkey-user` without their passkey.
  * **Why it works:** Incomplete cryptographic or state validation during authentication lets an attacker bypass passkey possession.

* **Passkey Hijack**
  * **Where to go:** Passkey / WebAuthn registration and login flow.
  * **What to do:** Register or bind a passkey to `passkey-user` due to a flaw in passkey enrollment/ownership checks, then log in with it.
  * **Why it works:** Missing authorization on passkey registration lets an attacker attach their credential to another account.

* **Reset Bjoern's Password**
  * **Where to go:** OSINT/hints and `/#/forgot-password`.
  * **What to do:** Find the answer to Bjoern's (`bjoern@juice-sh.op`) internal account security question and reset his password.
  * **Why it works:** Knowing the answer to the security question lets you reset the password through the recovery form.

* **Reset Morty's Password**
  * **Where to go:** OSINT/hints and `/#/forgot-password`.
  * **What to do:** Decode/unobfuscate Morty's (`morty@juice-sh.op`) security question answer and submit it (guessing/trying variations if needed) on Forgot Password.
  * **Why it works:** Decoding obfuscated clues reveals the expected security question answer.

* **Retrieve Blueprint**
  * **Where to go:** Product images/assets (`/assets/public/images/products/...`) or `/ftp`.
  * **What to do:** Find and download the product blueprint file directly without paying.
  * **Why it works:** Blueprint files are stored in publicly accessible paths without entitlement checks.

* **Supply Chain Attack**
  * **Where to go:** Advisories/CVEs and **Contact Us** (`/#/contact`).
  * **What to do:** Find the supply-chain issue affecting credentials/packages and submit its advisory URL, CVE, or identifier via **Contact Us**.
  * **Why it works:** Linking the specific CVE or advisory proves you identified the supply-chain risk.

* **Two Factor Authentication**
  * **Where to go:** Login flow with 2FA for `wurstbrot@juice-sh.op`.
  * **What to do:** Obtain/derive `wurstbrot`'s TOTP secret/code, generate the 6-digit code, and complete the 2FA login.
  * **Why it works:** Time-based one-time passwords (TOTP) can be generated if the shared secret or leak is obtained.

* **Unsigned JWT**
  * **Where to go:** `Authorization: Bearer <token>` header on authenticated API requests.
  * **What to do:** Build a JWT with `"alg": "none"`, `"email": "jwtn3d@juice-sh.op"`, and no signature, then send it in the `Authorization` header.
  * **Why it works:** Accepting `"alg": "none"` skips signature verification, letting forged claims be trusted.

* **XXE DoS**
  * **Where to go:** XML parser endpoint.
  * **What to do:** Send an XML payload with recursive/expanding entities to tie up the XML parser.
  * **Why it works:** Entity expansion without limits causes CPU and memory spikes during XML parsing.

* **Arbitrary File Write**
  * **Where to go:** File upload/archive/write endpoint.
  * **What to do:** Exploit a path/write flaw to overwrite the Legal Information file on the server.
  * **Why it works:** Unchecked write paths allow overwriting existing server files.

* **Forged Coupon**
  * **Where to go:** Frontend/backend coupon logic and shopping basket (`/#/basket`).
  * **What to do:** Inspect how coupon codes are encoded/validated in the app, generate a code for at least `80%` off, and apply it in your basket.
  * **Why it works:** Predictable or client-visible coupon encoding lets you craft valid high-discount codes.

* **Forged Signed JWT**
  * **Where to go:** `Authorization: Bearer <token>` header.
  * **What to do:** Create a JWT for `"email": "rsa_lord@juice-sh.op"` using the public key/algorithm flaw or weak signing key and send it in `Authorization`.
  * **Why it works:** Key/algorithm confusion or weak keys allow forging a token that passes signature verification.

* **Imaginary Challenge**
  * **Where to go:** Challenge API/endpoints (such as `/api/Challenges/999`).
  * **What to do:** Send a request referencing challenge ID `999`.
  * **Why it works:** A joke/meta challenge (`#999`) triggers when queried directly even though it isn't a normal listed challenge.

* **Login Support Team**
  * **Where to go:** Code/hints and `/#/login`.
  * **What to do:** Find or brute-force the support team (`support@juice-sh.op`) credentials and log in normally.
  * **Why it works:** Discovering or guessing valid support credentials allows standard login without SQL injection.

* **Multiple Likes**
  * **Where to go:** Product reviews (`POST /rest/products/reviews`).
  * **What to do:** Send the like request for the same review at least 3 times while logged in as the same user.
  * **Why it works:** Missing per-user duplicate-like tracking lets the same account increment likes repeatedly.

* **Premium Paywall**
  * **Where to go:** Premium challenge UI/routes/API.
  * **What to do:** Bypass or unlock the paywall check to view the premium challenge content.
  * **Why it works:** Relying on client-side gating or exposed content allows viewing restricted challenge info.

* **SSRF**
  * **Where to go:** Endpoint/field that fetches a URL on the server (such as an image/import URL).
  * **What to do:** Enter an internal address (like `http://localhost:3000` or an internal service URL) so the server makes the request.
  * **Why it works:** The server fetches user-supplied URLs without blocking internal/loopback addresses.

* **SSTi**
  * **Where to go:** Server-rendered template fields (such as profile/username/order fields).
  * **What to do:** Inject a template expression (like `{{7*7}}` or template syntax) and escalate to execute commands on the server.
  * **Why it works:** Putting raw user input into a template engine evaluates expressions/code on the server.

* **Successful RCE DoS**
  * **Where to go:** Command/code/deserialization sink.
  * **What to do:** Send a single timed delay/sleep command (no infinite loop) so the server pauses for a set period.
  * **Why it works:** Executing a timed sleep command holds up execution without needing an infinite loop.

* **Video XSS**
  * **Where to go:** Promo video subtitles/tracks/parameters.
  * **What to do:** Insert `</script><script>alert(`xss`)</script>` so it breaks out of the script/tag context in the video player.
  * **Why it works:** Unescaped text inside or around the video player closes the existing tag and runs injected JavaScript.

* **Wallet Depletion**
  * **Where to go:** Wallet withdrawal endpoint/contract.
  * **What to do:** Exploit a race condition or balance check flaw to withdraw more ETH than your deposited balance.
  * **Why it works:** Checking balance before updating/locking state during concurrent or repeated withdrawals allows draining extra funds.
