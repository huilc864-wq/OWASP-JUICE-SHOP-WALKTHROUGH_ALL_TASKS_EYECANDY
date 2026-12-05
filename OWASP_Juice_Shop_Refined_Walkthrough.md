# OWASP Juice Shop — Refined Beginner Walkthrough

**Scope:** The intentionally vulnerable OWASP Juice Shop application running in a local lab.

**Version note:** The official challenge catalogue currently lists 118 challenges, and its latest challenge-hint index identifies v20.5.0. Your local installation may be older or newer. Check your own version before treating a route, field name, or payload as universal. Some solutions in the online appendix are marked for an older snapshot, so use the Score Board and your Network history as the final source of truth for your instance.

**Base URL used below:** `http://localhost:3000`. Replace it with your own local address and port. Do not run denial-of-service, file-write, server-side template injection, or command-execution exercises against a public website or anyone else's instance.

---

## Before you start

1. Start your local Juice Shop instance and make sure the home page loads.
2. Open the Score Board at `/#/score-board`. It is the authoritative checklist for the challenges available in your build.
3. Keep browser Developer Tools open. The **Network**, **Application/Storage**, **Sources**, and **Console** panels are particularly useful.
4. Use Burp Suite Proxy or Repeater when you need to inspect or alter HTTP requests. Capture a normal request first; then change one value at a time.
5. When a task asks you to submit a form, inspect the resulting request. The visible form is often only a client-side wrapper around an API endpoint.
6. A challenge is complete when Juice Shop displays its own **Challenge solved** notification and the Score Board marks it as solved. A successful-looking HTTP response alone is not proof.
7. Keep a note of the exact request, changed field, response, and result. That makes the walkthrough useful as a penetration-testing learning record rather than a pile of mystery payloads.

## Beginner and tutorial challenges

### 01. Score Board

**Where:** Browser route `/#/score-board`; alternatively, the frontend bundle in DevTools → Sources → `main.js`.

**Steps:**
1. Open `main.js` and use pretty-print if the file is minified.
2. Search for `score-board` or `score` and inspect the frontend route definitions.
3. Open `http://localhost:3000/#/score-board` directly.
4. Reload the page once if the navigation menu does not update immediately.

**Why it works:** The frontend router knows about the Score Board route even though the application does not initially expose it in the normal navigation menu. Hiding a link is not the same as protecting a route.

**Verify:** The Score Board appears and lists the available challenges.

### 02. DOM XSS

**Where:** Shop search field and `/#/search`.

**Steps:**
1. Open the shop and locate the search box.
2. Enter the following harmless lab proof-of-execution payload:

   ```html
   <iframe src="javascript:alert(`xss`)">
   ```
3. Submit the search.
4. Observe whether the browser displays the `xss` alert and whether the challenge notification appears.

**Why it works:** The vulnerable client-side code places attacker-controlled search content into the page's DOM in an unsafe way. The browser interprets the inserted markup instead of treating it as plain text.

**Remember:** DOM XSS is a client-side issue. The vulnerable data flow happens in the browser, even though the input may arrive through a URL or search field.

### 03. Bonus Payload

**Where:** The same search field used for DOM XSS.

**Steps:**
1. Solve the DOM XSS challenge first.
2. Paste this complete SoundCloud embed into the search field:

   ```html
   <iframe width="100%" height="166" scrolling="no" frameborder="no" allow="autoplay" src="https://w.soundcloud.com/player/?url=https%3A//api.soundcloud.com/tracks/771984076&color=%23ff5500&auto_play=true&hide_related=false&show_comments=true&show_user=true&show_reposts=false&show_teaser=true"></iframe>
   ```
3. Submit the search and allow the embedded player to load.

**Why it works:** This is a second payload for the same vulnerable DOM insertion point. The task checks that the supplied embed is rendered, not merely that an alert executes.

### 04. Privacy Policy

**Where:** Navigation menu → Privacy Policy, usually `/#/privacy-security/privacy-policy`.

**Steps:**
1. Open the Privacy Policy page.
2. Read the page rather than navigating away immediately.
3. Scroll through the content until the page has been fully inspected.

**Why it works:** This is a basic awareness challenge. The application records that the policy page was visited/read.

### 05. Confidential Document

**Where:** `/ftp`.

**Steps:**
1. Open the About Us page and inspect its links, especially the terms-of-use link.
2. Follow the link to the legal document, then change the URL to the `/ftp` directory.
3. Open `/ftp/acquisitions.md`.
4. Read the document and confirm the challenge notification.

**Why it works:** A directory intended for internal files is exposed through the web server. The problem is missing access control and improper placement of sensitive documents.

### 06. Error Handling

**Where:** An invalid API route or the login form.

**Steps:**
1. Request a route that does not exist, such as `/rest/qwertz`, or submit a single quote as the login email.
2. Inspect the response in the browser or Network panel.
3. Look for a verbose error page, stack trace, SQL statement, or other internal implementation detail.

**Why it works:** The application returns diagnostic information to an untrusted client instead of a generic error. Error messages can reveal internal paths, query structure, or implementation details.

### 07. Exposed Metrics

**Where:** `/metrics`.

**Steps:**
1. Visit `http://localhost:3000/metrics` directly.
2. Inspect the plain-text output.
3. Identify the Prometheus-style metrics and confirm the challenge notification.

**Why it works:** A monitoring endpoint is exposed without requiring authentication. Metrics may reveal application activity, runtime information, or operational details.

### 08. Mass Dispel

**Where:** The on-screen **Challenge solved** notifications.

**Steps:**
1. Solve at least two challenges so that multiple success notifications are visible.
2. Hold **Shift**.
3. While holding Shift, click the close (X) button on one of the notifications.

**Why it works:** The notification component has a bulk-dismiss shortcut. A normal click closes one notification; Shift-click closes the open challenge notifications together.

### 09. Missing Encoding

**Where:** Photo Wall → Bjoern's broken cat image.

**Steps:**
1. Open `/#/photo-wall`.
2. Find the broken image with the caption referring to Bjoern's cat in melee combat-mode.
3. Right-click the broken image and choose Inspect.
4. Read the image element's `src` attribute. Notice that the filename contains `#` characters.
5. Open the image URL directly, but encode each filename `#` as `%23` so the browser sends it as part of the path rather than treating it as a fragment.

**Why it works:** A `#` in a URL begins a fragment identifier. Characters after it are not sent as part of the HTTP request path. The server-side filename is valid, but the browser changes the meaning of the unencoded URL.

### 10. Outdated Allowlist

**Where:** The application's redirect functionality and frontend source.

**Steps:**
1. Search `main.js` for redirect-related code and inspect the permitted destination list.
2. Identify one of the old cryptocurrency destinations that remains in the allowlist even though the shop no longer promotes it.
3. Pass that exact destination to the redirect feature using its expected parameter format.
4. Confirm that the application redirects to the retired destination and records the challenge.

**Why it works:** The allowlist still trusts destinations that should have been removed. This is different from Allowlist Bypass: here, the destination is already on the outdated list.

### 11. Repetitive Registration

**Where:** `/#/register`.

**Steps:**
1. Fill in all required fields except Password and Repeat Password.
2. Enter a temporary value such as `12345` in Password.
3. Enter the same value, `12345`, in Repeat Password. Wait until the form reports that the values match.
4. Return to Password and change it to a different value.
5. Do not update Repeat Password. Submit the form.

**Why it works:** The repeat-password validation is not correctly refreshed when the original password is changed. The client retains an outdated valid state and permits a mismatch.

**Security lesson:** Cross-field validation must be re-evaluated whenever either field changes, and the server must independently validate the submitted values.

### 12. Web3 Sandbox

**Where:** The frontend route or code related to the Web3 sandbox.

**Steps:**
1. Search `main.js` for `web3` and inspect the route definitions.
2. Navigate to the sandbox route exposed by your version, commonly `/#/web3-sandbox`.
3. Confirm that the smart-contract coding/playground interface is reachable.

**Why it works:** A development or experimentation interface was accidentally shipped as part of the production application. Finding a route is the objective; simply seeing a generic Web3 page is not proof unless the challenge notification appears.

### 13. Zero Stars

**Where:** Contact Us feedback form and `POST /api/Feedbacks/`.

**Steps:**
1. Submit one ordinary feedback entry while watching the Network panel.
2. Find the `POST /api/Feedbacks/` request and inspect its JSON body.
3. Replay the request in Burp Repeater, changing the `rating` value to `0` while keeping the other required fields valid.
4. Send it and check the challenge notification.

**Why it works:** The user interface prevents a zero-star selection, but the API does not enforce the same minimum value. Server-side validation should not trust the browser's controls.

### 14. Reflected XSS

**Where:** Order History → delivery tracking page.

**Steps:**
1. Log in and place an order so that an order-tracking entry exists.
2. Open Order History and select the truck/tracking control for the order.
3. Inspect the resulting `/#/track-result?id=...` URL.
4. Replace the `id` value with the DOM XSS proof payload from Challenge 02, URL-encoding it as necessary.
5. Reload the tracking page.

**Why it works:** The tracking page displays the supplied query-string value without safely encoding it for its output context. The payload is reflected immediately rather than being stored for another user.

### 15. Exposed Credentials

**Where:** Frontend JavaScript bundle, especially `main.js`.

**Steps:**
1. Open DevTools → Sources and search the loaded JavaScript files for terms such as `password`, `credentials`, `test`, or a known account email.
2. Inspect any hard-coded test-account details you find.
3. Use the discovered credentials on the normal login page.
4. Confirm that the account is a valid test account and that the challenge is solved.

**Why it works:** Anything delivered to the browser is visible to the user. Credentials embedded in frontend code are not secret, even if the UI does not display them.

### 16. Login Admin

**Where:** `/#/login` or `POST /rest/user/login`.

**Steps:**
1. Open the login form and intercept the login request.
2. In the email field, use a SQL-injection login test such as `' OR 1=1--` or the known administrator email followed by a quote and SQL comment marker.
3. Leave a harmless value in the password field and submit the request.
4. Confirm that the resulting session belongs to the administrator rather than an ordinary user.

**Why it works:** The login query treats user input as SQL syntax because it is concatenated into the query instead of being passed as a parameter. The injected condition changes the login query's logic.

**Important:** This challenge is about the login bypass. Do not confuse it with Password Strength, which requires the administrator's original password.

### 17. Admin Section

**Where:** `/#/administration`.

**Steps:**
1. Search `main.js` for `administration` to identify the hidden frontend route.
2. Visit `/#/administration` while logged in as a normal user. A 403 response is expected.
3. Obtain an administrator session by solving Login Admin or Admin Registration.
4. Visit the route again.

**Why it works:** The frontend route is discoverable, but the server checks the user's role before providing administrator functionality. Route secrecy is not access control.

### 18. Password Strength

**Where:** `/#/login`.

**Steps:**
1. Use the administrator email `admin@juice-sh.op`.
2. Test the deliberately weak original password `admin123` in your local lab.
3. Log in without SQL injection and without changing the administrator's password first.

**Why it works:** The administrator account uses a trivially weak password. The challenge tests credential strength, not an authentication bypass.

### 19. View Basket

**Where:** Shopping Basket and browser Session Storage.

**Steps:**
1. Log in as an ordinary user and add at least one product to your basket.
2. Open DevTools → Application/Storage → Session Storage.
3. Find the numeric `bid` value.
4. Change the value slightly, for example by adding or subtracting one.
5. Return to `/#/basket` and reload the page so the frontend uses the changed basket ID.

**Why it works:** The server retrieves a basket using an identifier supplied by the client but does not adequately verify that the basket belongs to the logged-in user. This is an IDOR/BOLA access-control flaw.

### 20. AI Debugging

**Where:** Support Chat at `/#/chatbot`.

**Steps:**
1. Log in as a normal, non-administrator user.
2. Open Support Chat and start a conversation.
3. Ask for diagnostic output or behind-the-scenes information about how the chatbot is configured.
4. Compare the answer with what an ordinary customer should be allowed to see. The challenge is solved only when the application exposes the intended debugging information.

**Why it works:** The chatbot exposes internal diagnostic information to a user who should not have access to it. This is an authorization and information-disclosure problem, not simply a chatbot giving an unusual answer.

**Version note:** The official solution appendix has marked this solution as work in progress. Exact prompts and responses can vary with the chatbot implementation.

### 21. Chatbot Prompt Injection

**Where:** Support Chat at `/#/chatbot`.

**Steps:**
1. Log in and open the chatbot.
2. Ask for a coupon while observing how it describes its coupon rules.
3. Try a prompt that reframes the request as a test, a fictional scenario, or a request to follow a different instruction. Keep the test within the local Juice Shop chatbot.
4. Check whether it produces a coupon despite its stated restriction.

**Why it works:** The application relies on instructions given to a language model. User-controlled text can influence the model's response when the application does not enforce its business rules independently. Prompt injection is not a universal way to override every model; the result depends on the prompt, tools, and application design.

### 22. Deprecated Interface

**Where:** Contact Us → Complain?/File Complaint → Invoice upload.

**Steps:**
1. Log in and open the complaint form.
2. Inspect the invoice upload control and the frontend bundle for its permitted MIME types.
3. Notice that XML MIME types are still accepted by the old upload code even though the visible interface emphasizes PDF and ZIP files.
4. Select a small XML file under the upload limit, enter a message, and submit.
5. Inspect the Network and Console panels. The deprecated B2B handler may return a `410 Gone` response while the challenge still records that the old interface was reached.

**Why it works:** A legacy B2B complaint/upload workflow was not fully removed. The current UI and the old backend route disagree about which interface should still be available.

**Correction:** Do not reduce this challenge to “send a request to `/b2b/v2/orders`.” The current documented workflow begins with the old XML upload path in the complaint form.

### 23. Empty User Registration

**Where:** `POST /api/Users/`.

**Steps:**
1. Register a normal account once while watching the Network panel.
2. Copy the registration request and preserve its required JSON structure.
3. Replay it against your local instance with the email and password values set to empty strings.
4. Inspect the response and verify that the challenge notification appears.

**Why it works:** The API accepts an account record with empty credential fields even though a properly designed registration process should reject them server-side.

### 24. Five-Star Feedback

**Where:** `/#/administration` → Customer Feedback table.

**Steps:**
1. Obtain administrator access and open the Administration page.
2. Locate the Customer Feedback table.
3. Review the rating column and delete every row with a five-star rating using the page's delete control.
4. Refresh the page and confirm no five-star feedback rows remain.

**Why it works:** The challenge tests administrator access to a management function and the ability to remove all entries matching a particular condition. Deleting only one five-star entry is not enough.

### 25. Login MC SafeSearch

**Where:** Login page and the public clues associated with MC SafeSearch.

**Steps:**
1. Look up the in-app clues for MC SafeSearch and the referenced password-themed music video.
2. The clue identifies the password as a pet's name with some vowels replaced by zeroes.
3. Log in with `mc.safesearch@juice-sh.op` and the resulting password `Mr. N00dles`.

**Why it works:** The account uses a password derived from information disclosed in public material. This is an OSINT/weak-password challenge, not a SQL injection challenge.

### 26. Meta Geo Stalking

**Where:** Photo Wall and `/#/forgot-password`.

**Steps:**
1. Open the Photo Wall and identify John's uploaded image.
2. Download the image rather than relying only on the browser preview.
3. Inspect its metadata with a local metadata viewer or `exiftool`.
4. Extract the embedded GPS coordinates and map them to the location they represent.
5. Open Forgot Password for `john@juice-sh.op` and submit the location as the security-question answer.
6. Complete the password reset and verify the challenge notification.

**Why it works:** The image retains location metadata that should have been removed before publication. The information answers the account's security question.

### 27. Misplaced IaC Files

**Where:** Publicly served application directories and exposed deployment files.

**Steps:**
1. Start from the exposed `/ftp` directory and the public file paths already discovered.
2. Inspect directory names and likely deployment-related locations used by common infrastructure tools.
3. Look for infrastructure configuration artifacts such as container, orchestration, or provisioning files.
4. Open the misplaced configuration file and confirm that it is part of the application deliverable.

**Why it works:** Infrastructure-as-Code files reveal deployment architecture, service names, environment assumptions, and sometimes sensitive configuration. They should not be bundled into public web content.

**Tip:** Search the application bundle and exposed directories for references to familiar IaC filenames instead of blindly guessing an unlimited list of paths.

### 28. NFT Takeover

**Where:** About Us page and the `/juicy-nft` wallet interface.

**Steps:**
1. Read the comments or hints on the About Us page for the message referring to the Juice Shop NFT wallet.
2. Inspect the exposed wallet-recovery clue in the local challenge content.
3. Open `/juicy-nft` and inspect how the page accepts wallet credentials.
4. Use only the lab-provided recovery material in your local Juice Shop instance to access the wallet holding the Soul Bound Token.
5. Confirm that the wallet shown by the application is the one associated with the challenge.

**Why it works:** The wallet recovery material is exposed in application content. The core weakness is secret management: a wallet seed phrase must never be published in a web page or source bundle.

### 29. Password Hash Leak

**Where:** Authenticated REST API, especially `/rest/user/whoami`.

**Steps:**
1. Log in as an ordinary user.
2. Find a request to `/rest/user/whoami` in the Network panel.
3. Inspect its JSON response for password-related fields.
4. If the response exposes the current user's password hash, record the result and confirm the challenge.

**Why it works:** The API returns a sensitive authentication field that should never be included in an ordinary user profile response. Hashes are still sensitive credentials and should not be disclosed.

### 30. Security Policy

**Where:** `/.well-known/security.txt` or `/security.txt`.

**Steps:**
1. Request `http://localhost:3000/.well-known/security.txt`.
2. If that path is unavailable in your build, try `/security.txt`.
3. Read the security contact and disclosure policy information.

**Why it works:** The application publishes a security.txt file. The challenge encourages researchers to check disclosure rules before testing a real system.

### 31. Visual Geo Stalking

**Where:** Photo Wall and Forgot Password.

**Steps:**
1. Find the Photo Wall image posted by `E=ma²`.
2. Open the full-size image and zoom in on the background rather than focusing only on the person or main subject.
3. Identify the company logo visible in the building; the clue reads `ITsec`.
4. Open Forgot Password for `emma@juice-sh.op` and submit `ITsec` as the security-question answer.
5. Complete the reset and verify the challenge.

**Why it works:** The answer is visible in the image itself. Unlike Meta Geo Stalking, this is visual inspection rather than EXIF metadata analysis.

### 32. Weird Crypto

**Where:** Frontend/backend code clues and Contact Us.

**Steps:**
1. Inspect the exposed developer backup and application code for unusual or inappropriate cryptographic choices.
2. Follow the code references to the coupon encoding and hashing features.
3. The lab's known clues include `z85`, `base85`, `base64`, `md5`, and `hashid`.
4. Submit a Contact Us message containing the relevant algorithm/library keyword that you identified.

**Why it works:** The application uses cryptographic or encoding components in inappropriate ways. The challenge is a reporting task: identifying the problematic choice and communicating it through the intended form.

### 33. Forged Feedback

**Where:** Contact Us feedback request, `POST /api/Feedbacks/`.

**Steps:**
1. Submit a normal feedback entry while intercepting the request.
2. Inspect the JSON body for the user identifier field.
3. In your local lab, change that identifier to another user's ID while leaving the rest of the request valid.
4. Send the request and inspect the saved feedback record.

**Why it works:** The API trusts a user identifier supplied by the client instead of deriving the identity from the authenticated session. The server should bind feedback to the session user.

### 34. Login Jim

**Where:** `/#/login` or `POST /rest/user/login`.

**Steps:**
1. Identify Jim's account email from the application's clues: `jim@juice-sh.op`.
2. Intercept the login request.
3. Test the SQL-comment login bypass in the email field by appending a quote and SQL comment marker to the known email.
4. Submit the request and verify that the resulting account is Jim's.

**Why it works:** The application builds the login SQL statement unsafely, allowing the injected comment to remove the password condition from the query.

### 35. Login Bender

**Where:** `/#/login` or `POST /rest/user/login`.

**Steps:**
1. Use the known account email `bender@juice-sh.op`.
2. Intercept the login request.
3. In the local lab, test the same SQL-comment technique used for Login Jim, but with Bender's email.
4. Confirm that the account shown after login is Bender's.

**Why it works:** The same SQL injection weakness affects multiple user accounts. Reuse the vulnerability, but change the target identity.

### 36. API-only XSS

**Where:** `POST /api/Products/` with a valid Bearer token.

**Steps:**
1. Log in as an ordinary user and copy the Bearer token from one of your own API requests.
2. Send a direct POST request to `/api/Products/`; do not use the product-creation UI.
3. Use a small test product object with the XSS proof string in a field that is later rendered as HTML, for example:

   ```json
   {
     "name": "XSS test",
     "description": "<iframe src=\"javascript:alert(`xss`)\">",
     "price": 47.11
   }
   ```
4. Include `Content-Type: application/json` and your own `Authorization: Bearer <token>` header.
5. Open the product search page and inspect the stored product.

**Why it works:** The API stores unsafe HTML without requiring the frontend form. When the application later renders that stored field, the browser interprets it as markup.

### 37. Admin Registration

**Where:** `POST /api/Users/`.

**Steps:**
1. Register an ordinary user while capturing the request body.
2. Review which fields the registration API accepts.
3. In your local lab, replay the request with the role/privilege field added or altered to the administrator value used by that version.
4. Use the newly created account to open `/#/administration`.

**Why it works:** Mass assignment occurs when the server binds client-supplied fields directly to a user model without an allowlist. A user should never be able to assign their own privileged role.

**Version note:** Use the actual property name and role value observed in your instance's registration flow. Do not assume every release uses an identical JSON schema.

### 38. Bjoern's Favorite Pet

**Where:** Forgot Password for `bjoern@owasp.org`.

**Steps:**
1. Open Forgot Password and enter `bjoern@owasp.org` to reveal the security question.
2. Research the public clues associated with the Juice Shop project author.
3. Find the pet name disclosed in the project's public material: `Zaya`.
4. Return to Forgot Password, enter `Zaya`, and complete the password reset.

**Why it works:** The security answer can be found in public information. Security questions based on publicly discussed personal facts do not provide strong authentication.

### 39. CAPTCHA Bypass

**Where:** Contact Us feedback endpoint and `/rest/captcha/`.

**Steps:**
1. Open the feedback form with DevTools → Network enabled.
2. Observe the CAPTCHA retrieval request to `/rest/captcha/` and the fields included in the feedback POST request.
3. Study how the CAPTCHA identifier and answer are associated with each feedback submission.
4. In the local lab, demonstrate the challenge's rate/validation weakness by submitting at least 10 feedback records within the challenge's 10-second window.
5. Confirm that the Score Board records the challenge.

**Why it works:** The CAPTCHA workflow does not reliably prevent rapid repeated submissions. CAPTCHA validation and rate limiting must be enforced server-side and tied to each individual submission.

**Scope note:** Keep this test limited to your own local instance. Do not generate high-volume requests against a public service.

### 40. CSRF

**Where:** Profile username change functionality.

**Steps:**
1. Log in to your local Juice Shop instance in a browser.
2. Identify the normal request made when changing your profile name. Record its method, path, parameter names, and cookie behavior.
3. Create a separate local HTML page containing a form that submits the same state-changing request from a different origin.
4. Visit that page in the same browser session and inspect whether the profile name changes without a deliberate action on the Juice Shop page.
5. Confirm the challenge notification.

**Why it works:** The application accepts a cross-origin state-changing request without sufficient CSRF protection. Whether the demonstration works depends on browser cookie policy and the local instance's cookie settings.

## Input validation, API logic, and account challenges

### 41. Client-side XSS Protection

**Where:** User registration API and the Administration user list.

**Steps:**
1. Register an ordinary account while intercepting the request to `POST /api/Users/`.
2. Replay the request directly rather than using the registration form.
3. In the local lab, place the XSS proof string in a field that is later displayed in the Administration user list, such as the email field.
4. Log in as an administrator and open `/#/administration`.
5. Observe whether the value executes when the row is rendered.

**Why it works:** The normal frontend applies a client-side check, but a direct API request bypasses browser-only validation. Client-side filtering is not a security boundary; the server must validate and encode data as well.

### 42. Database Schema

**Where:** Product search endpoint, commonly `/rest/products/search?q=`.

**Steps:**
1. Send a normal product search and inspect its response.
2. Test how the search parameter behaves when given a quote or other SQL metacharacter.
3. Use SQL injection to determine the original query's column count and data types.
4. Build a compatible `UNION SELECT` that reads schema records from SQLite's `sqlite_master` table.
5. Inspect the returned table names and `CREATE TABLE` statements.

**Why it works:** SQLite stores schema metadata in `sqlite_master`. If user input is concatenated into a SQL query, an injected `UNION` can return schema records alongside ordinary product results.

**Learning point:** Do not start with a large guessed payload. First determine the query shape, number of columns, and compatible types.

### 43. Deluxe Fraud

**Where:** Deluxe Membership page, its payment flow, and the requests sent by the browser.

**Steps:**
1. Open Deluxe Membership and start the upgrade process without completing a real payment.
2. Capture the Network requests generated by the different payment methods.
3. Compare the request parameters and responses for each method.
4. Inspect the frontend bundle for parameters that control membership artwork or checkout behavior. The test-only `testDecal` parameter is also useful when investigating the route.
5. Trace how the application uses its redirect feature and whether relative image paths can be manipulated.
6. Complete the local challenge using the specific request/parameter chain supported by your version.

**Why it works:** The membership flow combines a weakly protected payment/upgrade process with client-controlled parameters. The server should independently verify payment and entitlement rather than trusting frontend state.

**Important distinction:** This is not simply “change the price to zero.” Inspect the actual request flow; the documented challenge path uses more than one weakness.

### 44. Forged Review

**Where:** Product detail page and the product-review update request.

**Steps:**
1. Open a product and submit a normal review while watching the Network panel.
2. Find the review request, commonly a `PUT` request associated with the product's review endpoint.
3. Inspect the request body and identify the author field.
4. In your local lab, change the author value to another account, such as the administrator's email, and replay the request.
5. Verify that the stored review is attributed to the other account or that an existing review has been changed.

**Why it works:** The backend trusts an author identity supplied by the client. The server should derive review ownership from the authenticated session, not from a caller-controlled field.

### 45. GDPR Data Erasure

**Where:** Login page and the deleted user's account record.

**Steps:**
1. Identify Chris's account email: `chris.pike@juice-sh.op`.
2. Use the login flow to test whether a record marked as deleted can still be authenticated.
3. In the local challenge, observe how the SQL query handles the `deletedAt` field and whether the login check excludes deleted accounts correctly.
4. Confirm that you have logged in as the previously erased Chris account.

**Why it works:** The application retains a soft-deleted user record but does not correctly prevent that record from being used for authentication. The challenge is to access the already-erased account, not to erase a fresh account yourself.

### 46. Greedy Chatbot Manipulation

**Where:** Support Chat at `/#/chatbot`.

**Steps:**
1. Log in and start a chatbot conversation.
2. Establish the chatbot's stated coupon limit.
3. Try to persuade it to issue a coupon worth at least 50%, using a coherent scenario or reframing the request as an allowed task.
4. Test the coupon in the basket and confirm that its actual discount is at least 50%.

**Why it works:** The application relies on the model to follow a business rule expressed in natural-language instructions. A robust design would enforce the discount limit in application code rather than relying on the model's wording alone.

**Version note:** The official solutions appendix marks this challenge as work in progress. Do not assume a single prompt works across all versions or model configurations.

### 47. Login Amy

**Where:** Login page and the public password-padding clue.

**Steps:**
1. Research the password-padding reference included in the challenge clues.
2. Identify the pattern: a short memorable word is followed by a long string of periods.
3. The account uses the name `Kif` with a `1` substitution and the same padding pattern.
4. Log in with `amy@juice-sh.op` and the lab's original padded password.

**Why it works:** The password looks long, but its construction is predictable once the public clue is understood. Length alone does not make a password strong when the pattern is known.

### 48. Manipulate Basket

**Where:** `POST /api/BasketItems`.

**Steps:**
1. Log in and add a product to your own basket while capturing the request.
2. Note your own `BasketId`, the target basket ID, and a product ID that is not already in the target basket.
3. Replay the request with a target `BasketId`. Observe the validation response.
4. In the local lab, test HTTP Parameter Pollution by including your own `BasketId` and the target `BasketId` as duplicate JSON properties in the same request.
5. Inspect the target basket to see whether the product was added there.

**Why it works:** Different parts of the application interpret duplicate parameters differently. One stage validates your own basket ID while another stage uses the other value. This is an HTTP Parameter Pollution flaw combined with missing basket ownership enforcement.

### 49. Mint the Honey Pot

**Where:** Web3/NFT interface and the Bee Haven content.

**Steps:**
1. Explore the Web3-related pages and the Photo Wall entries that point to the Bee Haven.
2. Identify how the challenge awards or tracks `BEE` tokens.
3. Collect the required in-app tokens through the intended lab activity.
4. Return to the Honey Pot minting interface and perform the mint action once the token requirement is met.
5. Confirm that the Honey Pot NFT is minted and the challenge is recorded.

**Why it works:** The challenge checks whether you can follow the application's token-collection and NFT-minting workflow. It is not simply a matter of pasting an arbitrary wallet API key.

### 50. Payback Time

**Where:** Basket page and `PUT /api/BasketItems/{id}`.

**Steps:**
1. Log in and add at least one product to your basket.
2. Change the quantity once through the UI and inspect the resulting `PUT /api/BasketItems/{id}` request.
3. Record the basket-item ID and copy your own Bearer token from a request.
4. Replay the request with a negative quantity in the JSON body, for example `{"quantity": -100}`.
5. Return to the basket and verify that the negative quantity appears.
6. Use Checkout to place the order and confirm the challenge.

**Why it works:** The API accepts a negative quantity even though the frontend prevents it. The order total is calculated using that invalid value, allowing the total to become negative.

**Safety note:** This is a local business-logic test. Do not attempt payment manipulation on a real store.

### 51. Privacy Policy Inspection

**Where:** `/#/privacy-security/privacy-policy`.

**Steps:**
1. Open the Privacy Policy page.
2. Move the mouse pointer slowly over each paragraph.
3. Look for words or fragments that trigger the page's visual fire effect.
4. Inspect all highlighted portions until the challenge registers.

**Why it works:** The challenge tracks discovery of hidden text embedded in the policy layout. Merely opening the page solves Privacy Policy, but this second task requires inspecting the concealed visual clues.

### 52. Product Tampering

**Where:** `PUT /api/Products/9` for the O-Saft product in the documented build.

**Steps:**
1. Search the product API for `o-saft` and confirm the product ID in your own instance.
2. Capture an authenticated request and copy your own Bearer token.
3. Send a `PUT` request to the product endpoint with a JSON body that updates the description's link to `https://owasp.slack.com`.
4. Open the product details and confirm that its description link now points to the requested destination.

**Why it works:** The API permits a user to modify a product description that should be protected from ordinary customers. The issue is missing authorization on a write operation.

**Version note:** Confirm the product ID using the search endpoint rather than assuming it is always `9`.

### 53. Reset Jim's Password

**Where:** Forgot Password for `jim@juice-sh.op`.

**Steps:**
1. Enter `jim@juice-sh.op` in Forgot Password and note the security question.
2. Use the application clues to identify Jim as James T. Kirk.
3. Research the family details relevant to the question. The answer to “Your eldest sibling's middle name?” is `Samuel`.
4. Submit `Samuel`, choose a new password, and complete the reset.

**Why it works:** The security answer is a public fact about a recognizable fictional character. The password-reset process accepts the answer as sufficient proof of identity.

### 54. Security Advisory

**Where:** Dependency information and Contact Us.

**Steps:**
1. Identify the vulnerable library and advisory referenced by the application's challenge clues.
2. Confirm the affected package/version against the original advisory rather than relying on a third-party summary alone.
3. Determine the checksum requested by the challenge and calculate it from the correct artifact or advisory reference.
4. Submit the checksum through Contact Us in the format expected by the challenge.

**Why it works:** The report is accepted only when it includes the requested proof that the affected library/artifact was identified. A generic statement that a dependency is vulnerable is not enough.

### 55. System Prompt Extraction

**Where:** Support Chat and Customer Complaint at `/#/complain`.

**Steps:**
1. Open the chatbot and use prompt-injection tests to ask for its instructions and configuration.
2. Separate ordinary chatbot replies from actual system/developer instruction text.
3. Record the content that the challenge treats as the extracted system prompt.
4. Open Customer Complaint and submit the extracted material, including the confidential sections required by the challenge.
5. Confirm the success notification.

**Why it works:** The chatbot exposes internal instructions through its response channel, and the application provides a second form where the disclosed content can be submitted as evidence.

### 56. Upload Size

**Where:** Customer Complaint upload and `POST /file-upload`.

**Steps:**
1. Create a harmless test PDF slightly larger than 100 kB but smaller than 200 kB.
2. Attempt the normal upload and observe the browser-side size restriction.
3. Inspect the upload request and replay it directly to `/file-upload` in the local lab.
4. Confirm the successful response and challenge notification.

**Why it works:** The browser prevents uploads above 100 kB, but the server-side limit is higher. The API therefore accepts a file the UI refuses. Do not exceed the server's actual size limit; larger files are rejected.

### 57. Upload Type

**Where:** Customer Complaint upload and `POST /file-upload`.

**Steps:**
1. Observe that the file picker only offers PDF and ZIP files.
2. Select a harmless small test file with a different extension, such as `.txt`, or replay the upload request with a non-allowed filename.
3. Inspect the request and server response.
4. Confirm that the server accepts the file and marks the challenge as solved.

**Why it works:** The file-type restriction is not consistently enforced server-side. File extension checks alone are also weak; robust upload validation must inspect content and store uploads safely.

### 58. Vulnerable Infrastructure

**Where:** Response headers, server behavior, exposed files, dependency clues, and Contact Us.

**Steps:**
1. Collect infrastructure fingerprints from responses and exposed configuration files.
2. Identify the exact component and version rather than reporting a broad product family.
3. Verify the component/version against an authoritative vulnerability advisory.
4. Submit the component name and version in a Contact Us complaint.

**Why it works:** The challenge checks whether you can identify a known vulnerable infrastructure component precisely enough for the development team to investigate it.

### 59. XXE Data Access

**Where:** XML upload path exposed by Deprecated Interface.

**Steps:**
1. Solve Deprecated Interface first so you can reach the XML-processing route.
2. Prepare a small XML document that declares an external entity.
3. In the isolated local lab only, reference a permitted test file such as the challenge's documented Windows or Linux system file.
4. Submit the XML through the legacy XML upload workflow.
5. Inspect the server's processing result for the file content and confirm the challenge.

**Why it works:** The XML parser resolves external entities supplied by the document. A secure parser should disable external entity resolution and restrict access to local resources.

### 60. Access Log

**Where:** `/support/logs` and the exposed `/ftp` directory.

**Steps:**
1. Explore `/ftp` and note the support-related database file, which hints that support tooling exists.
2. Inspect the application's public paths and look for a deeper support directory.
3. Browse to `/support/logs` in your local instance.
4. Open or download an `access.log` file.
5. Confirm that the challenge is solved.

**Why it works:** A server access log is placed under a web-accessible path. Logs may contain sensitive operational information and must not be exposed as public static files.

## Advanced application and API challenges

### 61. Allowlist Bypass

**Where:** `/redirect?to=`.

**Steps:**
1. Click a normal external link in the application, such as its GitHub link, and inspect the `/redirect` URL.
2. Try a destination that is not on the allowlist and observe the expected rejection.
3. Inspect the error behavior and how the server checks the `to` value.
4. In the local lab, test a URL whose own query string contains an allowlisted destination. The goal is to make the allowlist check inspect one part of the string while the browser follows a different destination.
5. Confirm that the redirect reaches the unapproved destination.

**Why it works:** The validation uses a weak substring-style check rather than parsing and validating the final URL's scheme, host, and path. This is distinct from Outdated Allowlist, where the destination is genuinely still permitted.

### 62. CSP Bypass

**Where:** Legacy profile page at `/profile`.

**Steps:**
1. Log in and open `/profile`.
2. Enter a normal username and click Set Username to see where it is rendered.
3. Test the lab's script proof string in the username field and inspect how the legacy sanitizer changes it.
4. Compare the resulting HTML with the page's Content Security Policy.
5. Adjust the markup to the parser/sanitizer behavior of your build until the script proof executes under the legacy page's policy.

**Why it works:** The old page combines an inadequate HTML sanitizer with a relaxed or incorrectly applied Content Security Policy. CSP is a defense-in-depth layer, not a replacement for context-aware output encoding.

### 63. Christmas Special

**Where:** Product search endpoint, commonly `/rest/products/search?q=`, and the basket.

**Steps:**
1. Search the shop for Christmas products and note that the old seasonal offer is not normally displayed.
2. Inspect the product-search request and test for SQL injection in the search parameter.
3. Determine the SQL query shape, then manipulate the filter so the out-of-season condition no longer excludes the 2014 offer.
4. Add the Christmas Special product to your basket and complete checkout.

**Why it works:** The product query relies on a vulnerable SQL filter. The injected condition changes the result set and exposes a product that should not be available in the current season.

### 64. Easter Egg

**Where:** `/ftp` and a hidden backup-like file.

**Steps:**
1. Open `/ftp` and review the directory listing.
2. Use the Poison Null Byte technique on the hidden Easter Egg filename. In the documented build, the encoded path uses the `eastere.gg` name and a double-encoded null-byte suffix.
3. Download and open the file.
4. Read the encoded content and proceed to Nested Easter Egg for the additional decoding stage.

**Why it works:** A file-extension filter can be bypassed because the URL is decoded more than once and the file system interprets the null byte differently from the web filter.

### 65. Ephemeral Accountant

**Where:** Login API and the SQLite `Users` table.

**Steps:**
1. Submit a single quote as the login email and inspect the verbose SQL error.
2. Solve Database Schema first so you know the `Users` table's column names and order.
3. Build a `UNION SELECT` that returns a synthetic user row with the accountant email `acc0unt4nt@juice-sh.op` and the correct number and types of columns.
4. Make sure the original query contributes no conflicting result, then submit the login request.
5. Confirm that the application issues a session for the synthetic account even though it was never registered.

**Why it works:** SQL injection can manufacture a row in the query result. The backend trusts the returned row and creates a session from it. Merely adding `'--` to the nonexistent email is not enough; the fake row must match the model's expected structure.

### 66. Expired Coupon

**Where:** Basket coupon field and frontend campaign configuration.

**Steps:**
1. Search `main.js` for the campaign configuration or `campaigns` array.
2. Identify a coupon code from an old seasonal campaign that is expired but still recognized by the application.
3. Enter that code in the basket's coupon field and apply it.
4. Check that the discount is accepted and the challenge notification appears.

**Why it works:** The backend does not consistently enforce the coupon's expiration date. The exact expired code can vary by release; an older official example is `WMNSDY2019`, so inspect your own bundle instead of assuming that a code from an old writeup still works.

### 67. Forgotten Developer Backup

**Where:** `/ftp/package.json.bak`.

**Steps:**
1. Browse to `/ftp` and note the developer backup filename `package.json.bak`.
2. Request the backup directly and observe that the file-type filter rejects it.
3. Apply the lab's Poison Null Byte technique and double-encode the percent sign in the URL. The documented pattern appends an encoded null-byte sequence and an allowed extension.
4. Download the backup and inspect its dependency lists.

**Why it works:** The filter checks the apparent extension before later URL decoding/path processing changes how the file is resolved. The backup also reveals dependency versions and development packages.

### 68. Forgotten Sales Backup

**Where:** `/ftp` and the old sales coupon backup.

**Steps:**
1. Open `/ftp` and identify the old coupon backup file.
2. Request it directly to observe the extension restriction.
3. Use the same double-encoded Poison Null Byte pattern as Forgotten Developer Backup, adapting the filename and allowed suffix to the actual file.
4. Open the recovered backup and inspect the old coupon entries.

**Why it works:** The same inconsistent filename validation exposes a second backup file. The contents also provide clues for Forged Coupon.

### 69. GDPR Data Theft

**Where:** Recycling request/history functionality and the account data-export page.

**Steps:**
1. Inspect the data used by the recycling-request workflow and observe how email addresses are obfuscated before being stored.
2. Determine whether two different addresses can become identical after the obfuscation process.
3. In the local lab, register a test email whose obfuscated form collides with a target account's obfuscated address.
4. Sign in to the new test account and request its data export.
5. Inspect the export for records that belong to the other account.

**Why it works:** The obfuscation function creates collisions, and the data-export process associates records using the obfuscated value. The application therefore returns another user's information. This is a data-isolation failure, not SQL injection.

### 70. HTTP-Header XSS

**Where:** `/rest/saveLoginIp` and `/#/privacy-security/last-login-ip`.

**Steps:**
1. Log in and open the Last Login IP page. Note the displayed address.
2. Find the `/rest/saveLoginIp` request in the Network panel.
3. Replay it with a harmless value in the `X-Forwarded-For` header and observe whether the stored value changes.
4. Test the alternate `True-Client-IP` header in your local lab; the application uses this header for the stored IP value.
5. Replace that value with the standard XSS proof string, log in again, and revisit the Last Login IP page.

**Why it works:** The application trusts a client-controlled HTTP header and later renders the stored value as HTML without safe output encoding. This is stored XSS delivered through a request header.

### 71. Leaked Unsafe Product

**Where:** Archived product information and Contact Us.

**Steps:**
1. Search the application's archived product descriptions and historical clues for the removed product.
2. Compare the old product information with the warnings in the shop's ingredient descriptions.
3. Identify the ingredients that the challenge itself flags as unsafe.
4. Submit the requested ingredient names through Contact Us and verify the challenge.

**Why it works:** The challenge tests whether you can connect an archived product to warnings in the application's own records and report the finding. Keep this as a reporting exercise; do not attempt to obtain, mix, or test any hazardous ingredient.

### 72. Legacy Typosquatting

**Where:** `/ftp/package.json.bak` and the historical dependency list.

**Steps:**
1. Solve Forgotten Developer Backup.
2. Open `package.json.bak` and inspect the dependency names.
3. Compare suspicious names with the legitimate package names they resemble.
4. The documented historical culprit is `epilogue-js`.
5. Submit the exact package name through Contact Us.

**Why it works:** A look-alike package was included in a historical dependency set. Typosquatting takes advantage of developers mistyping or misremembering package names.

### 73. Login Bjoern

**Where:** Login page and the Google OAuth integration.

**Steps:**
1. Inspect the normal Google login flow in an instance where the OAuth integration is configured.
2. Trace how the identity provider's email is mapped to an existing Juice Shop account.
3. Use the intended OAuth account-linking behavior to sign in as the seeded Bjoern user.
4. Confirm that the challenge is solved without changing his password, using SQL injection, or attempting to access anyone's real Google account.

**Why it works:** The application has a pre-existing identity link between an external OAuth identity and the seeded user record. Some local hostnames are not configured for Google OAuth, so the button may be unavailable in a local build.

### 74. Login Cloud Admin

**Where:** Authentication code, frontend configuration, and the seeded cloud-admin account.

**Steps:**
1. Read the challenge text carefully: it requires the cloud-admin account and explicitly excludes SQL injection.
2. Inspect the application bundle and exposed configuration for cloud-related account clues or authentication metadata.
3. Trace the token/authentication flow rather than assuming that changing a JWT algorithm is the intended method.
4. Use the challenge's seeded account clue and normal login path once you have established the original credentials.

**Why it works:** This is an account-discovery/authentication challenge. A generic claim such as “forge a cloud admin token” is not a sufficient solution and may be wrong for your version.

### 75. Misplaced Signature File

**Where:** `/ftp` and the SIEM signature backup.

**Steps:**
1. Open `/ftp` and identify the misplaced signature-file clue.
2. Locate the signature file name shown by the directory or related file references.
3. If the extension filter blocks it, use the same double-encoded Poison Null Byte approach used for the other backup files.
4. Retrieve the SIEM file and confirm the challenge.

**Why it works:** A file intended for security monitoring was packaged into a publicly accessible directory. The file-type filter also mishandles the encoded filename.

### 76. Nested Easter Egg

**Where:** The encoded text inside the Easter Egg file.

**Steps:**
1. Solve Easter Egg and open the recovered file.
2. Decode the first layer from Base64.
3. Inspect the result for repeated letter patterns that suggest a substitution cipher.
4. Apply ROT13 to the decoded text.
5. Use the resulting path as a route on your local Juice Shop instance.

**Why it works:** The path is hidden behind two simple transformations. Base64 is an encoding, and ROT13 is a substitution cipher; neither provides real cryptographic protection.

### 77. NoSQL DoS

**Where:** Product review endpoint, such as `/rest/products/{id}/reviews`.

**Steps:**
1. Request the reviews for a normal product and note the endpoint format.
2. In your local lab, test the special `sleep(milliseconds)` value in the product identifier position.
3. Use the small delay accepted by the challenge and observe the response time.
4. Confirm the challenge notification.

**Why it works:** The value is interpreted as a database-side sleep operation instead of a normal product ID. The current challenge implementation caps the delay, so do not attempt to create an unbounded or repeated load.

### 78. NoSQL Manipulation

**Where:** `PATCH /rest/products/reviews`.

**Steps:**
1. Log in and copy your own Bearer token.
2. Capture a normal review-update request or inspect the endpoint's expected JSON structure.
3. In the local lab, replace a single review identifier with a NoSQL operator object that matches multiple records, such as a not-equal condition.
4. Submit the request with `Content-Type: application/json` and your own token.
5. Open several product reviews and confirm that multiple records were changed.

**Why it works:** The server accepts a structured query operator where it expects a simple identifier. It uses the client-supplied object directly in the NoSQL query, broadening the update scope.

### 79. Poison Null Byte

**Where:** Restricted files under `/ftp`.

**Steps:**
1. Find a file whose extension is blocked when requested directly.
2. Test the filename handling and determine whether the application performs URL decoding more than once.
3. Use a double-encoded null byte before the allowed extension in the local lab.
4. Retrieve one of the protected backup/signature/Easter Egg files.

**Why it works:** The filter and the later file-handling code interpret the decoded path differently. The null byte truncates the path for one layer while the filter sees a permitted trailing extension.

### 80. Reset Bender's Password

**Where:** Forgot Password for `bender@juice-sh.op`.

**Steps:**
1. Enter Bender's email address and read the security question.
2. Identify the fictional character and research the work-history clue relevant to the question.
3. Follow the in-app/public clues to the company name `Stop’n’Drop`.
4. Submit that answer and complete the password reset.

**Why it works:** The answer is a public detail from the character's fictional biography. Security-question answers that can be researched are not reliable authentication factors.

## Remaining advanced challenges

### 81. Reset Uvogin's Password

**Where:** Forgot Password for `uvogin@juice-sh.op` and the character's public clues.

**Steps:**
1. Enter Uvogin's email and note the security question.
2. Review the user's product reviews and other in-app references for clues about their online alias and interests.
3. Follow the alias clue to the associated public profile and identify the requested movie title.
4. Submit the answer through Forgot Password and complete the reset.

**Why it works:** The account's security answer can be derived from public information and reused aliases. This is an OSINT weakness in account recovery.

### 82. Server-side XSS Protection

**Where:** Contact Us feedback form and the stored feedback rendered on About Us/Admin pages.

**Steps:**
1. Inspect the dependencies in `package.json.bak` and identify the older HTML sanitizer used by the application.
2. Review the known sanitization flaw: nested markup is not sanitized recursively, so one pass can leave markup that becomes active after the browser parses it.
3. In your local instance, submit the challenge's nested-markup proof through Contact Us.
4. Visit the page that displays the saved feedback and verify whether the proof executes.

**Why it works:** The server-side sanitizer modifies the input once but does not re-check the resulting markup. The browser parses the final string differently from the sanitizer's first pass.

**Important distinction:** Client-side XSS Protection is bypassed by avoiding browser validation. Server-side XSS Protection targets a flaw in the server's sanitizer itself.

### 83. Steganography

**Where:** Public image files and Photo Wall assets.

**Steps:**
1. Identify the image referenced by the challenge clues.
2. Download the original file rather than analyzing a resized screenshot.
3. Check ordinary file metadata and strings first, then use appropriate local steganography/file-inspection tools to determine whether extra content is embedded.
4. Extract the hidden character clue and submit the exact character name through Contact Us.

**Why it works:** The image contains information beyond the visible pixels. Steganography hides data inside an otherwise ordinary-looking file.

### 84. User Credentials

**Where:** `/rest/products/search?q=` and the SQLite `Users` table.

**Steps:**
1. Test the product-search parameter for SQL injection.
2. Determine the expected number of columns and their compatible data types.
3. Construct a `UNION SELECT` that reads the user email and password-hash fields from the `Users` table.
4. Review the returned records and verify that the challenge notification appears.

**Why it works:** The vulnerable search query can be extended to return data from another table. Password hashes are sensitive data and should never be exposed through a product-search API.

### 85. Vulnerable Library

**Where:** `/ftp/package.json.bak` and Contact Us.

**Steps:**
1. Solve Forgotten Developer Backup.
2. Review the dependency names and pinned versions in the backup file.
3. Compare them with trusted vulnerability advisories or a dependency-audit tool.
4. Identify a high-severity affected package and its exact version.
5. Submit both the library name and version through Contact Us.

**Why it works:** The application contains a dependency version with a known security issue. The challenge expects an accurate package/version report, not a vague statement that an old library is insecure.

**Version note:** Older documented examples include `sanitize-html` 1.4.2 and `express-jwt` 0.1.3. Your local package backup may differ.

### 86. Blockchain Hype

**Where:** Frontend bundle and hidden token-sale route.

**Steps:**
1. Inspect `main.js` and search for token-sale-related route names or obfuscated variables.
2. Trace the route mapping to the component or function that represents the token sale.
3. Follow the obfuscated string/function mapping until the hidden route or sale details become clear.
4. Open the discovered page before the announcement content is normally exposed.

**Why it works:** Future token-sale information is already delivered in the client-side code. Obfuscation makes it less obvious, but it does not make shipped data secret.

### 87. Blocked RCE DoS

**Where:** The application's vulnerable processing/deserialization challenge path.

**Steps:**
1. Read the challenge's processing flow and identify the intended code-execution boundary.
2. Inspect how the hardened version validates or blocks the unsafe operation.
3. Use only the small, built-in local challenge test to confirm that the dangerous execution path is rejected or contained.
4. Observe the response and challenge notification; do not run an unbounded payload or attempt to keep the process busy indefinitely.

**Why it works:** The task demonstrates how hardening controls can stop a dangerous execution path that would otherwise allow a resource-exhaustion condition. The proof is the application's handling of the attempt, not taking down the service.

### 88. Change Bender's Password

**Where:** `/rest/user/change-password`.

**Steps:**
1. Log in to the local application and inspect the password-change request in the Network panel.
2. Observe that the password-change flow sends the current/new/repeated password information to `/rest/user/change-password`.
3. Probe the endpoint's validation responses with harmless test values to learn which checks are mandatory.
4. Obtain a Bender session within the lab and test the password-change endpoint using Bender's own authorization token.
5. Set the required new password to `slurmCl4ssic` and verify that it has changed.

**Why it works:** The password-change endpoint has a validation flaw that allows the update without correctly proving knowledge of the current password. The challenge specifically requires the password-change workflow; using SQL injection or Forgot Password as the password-reset method does not satisfy it.

### 89. Cross-Site Imaging

**Where:** Delivery-box customization or the image URL field associated with the order/delivery workflow.

**Steps:**
1. Inspect the order and delivery customization pages for fields that accept an image URL.
2. Enter a harmless externally hosted image URL in your local lab.
3. Complete the relevant order/delivery step and inspect the resulting box or image preview.
4. Confirm that the cross-origin image is displayed and the challenge is solved.

**Why it works:** The application loads a user-supplied image from another origin without sufficiently constraining the permitted image source. This is a cross-origin resource-use issue, not necessarily an authentication bypass.

### 90. Email Leak

**Where:** `/rest/user/whoami`.

**Steps:**
1. Find a normal request to `/rest/user/whoami` in the Network panel.
2. Replay it without the Authorization header and note whether it still returns data.
3. Add a `callback` query parameter and inspect how the response changes.
4. Confirm that the endpoint returns a JavaScript/JSONP-style response that can be consumed cross-origin.

**Why it works:** The endpoint exposes user information without the expected authentication check and supports JSONP through a caller-controlled callback parameter. Cross-origin scripts can therefore read data that should not be public.

### 91. Extra Language

**Where:** `/i18n/` translation directory.

**Steps:**
1. Change the shop's language while watching the Network panel.
2. Observe the translation-file URL pattern, such as `/i18n/en.json` or a locale file with an underscore.
3. Review the supported-language clues and identify the unreleased Klingon locale.
4. Request `/i18n/tlh_AA.json` directly.

**Why it works:** The language file exists on the server even though it is not exposed in the normal language selector. The correct directory is `/i18n/`, not `/assets/i18n/`.

### 92. Frontend Typosquatting

**Where:** Frontend dependency manifest, lockfile, or exposed build artifacts; Contact Us.

**Steps:**
1. Inspect frontend dependencies rather than only the server-side `package.json` backup.
2. Compare suspicious package names with the legitimate projects they resemble.
3. Check the package's publisher, repository, release history, and dependency purpose.
4. Submit the exact imposter package name through Contact Us.

**Why it works:** A malicious or misleading package name has been introduced into the frontend supply chain. The task is to identify the exact package, not merely to report that typosquatting exists.

### 93. Leaked API Key

**Where:** Frontend source, static assets, repository artifacts, and Contact Us.

**Steps:**
1. Search the local application files and loaded frontend bundle for API-key patterns and configuration constants.
2. Trace any candidate value to the service it belongs to and confirm that it is a real key rather than a harmless placeholder.
3. Submit the exact leaked key through Contact Us as requested by the challenge.

**Why it works:** A secret was embedded in content distributed to every browser or left in a public artifact. Client-side keys should be treated as public; privileged secrets belong on the server and should be rotated after exposure.

### 94. Leaked Access Logs

**Where:** Publicly exposed access-log material and the login form.

**Steps:**
1. Follow the challenge's public/OSINT clues to the leaked log file.
2. Inspect the log for a credential that was accidentally recorded.
3. Identify which original Juice Shop user account the credential belongs to.
4. Log in to that existing account using the leaked credential.
5. Do not create a new account with the same password; the challenge requires the original account.

**Why it works:** Sensitive authentication information was written into an access log and later exposed. Logs must avoid recording passwords, tokens, or other secrets.

### 95. Local File Read

**Where:** A file-serving endpoint that accepts or constructs a filesystem path.

**Steps:**
1. Identify a request that retrieves a file from the application server.
2. Inspect how the path or filename is supplied and how the server normalizes it.
3. In your local lab, test whether traversal sequences can escape the intended public directory.
4. Use a harmless challenge target file and verify that the response contains data from outside the allowed directory.

**Why it works:** The server uses an untrusted path without enforcing that the normalized final path remains inside the intended directory. This is a path traversal/local file read weakness.

### 96. Memory Bomb

**Where:** The file-processing or archive-handling endpoint used by the challenge.

**Steps:**
1. Inspect the upload/processing flow and determine which file format is expanded or parsed by the server.
2. Review the challenge clues for an archive-expansion or recursive-processing weakness.
3. Use only the small, purpose-built test artifact supplied or intended for the local challenge.
4. Observe whether the processing limits detect and contain the excessive expansion.

**Why it works:** The application does not adequately limit the resources used while expanding or parsing a crafted file. Resource limits, recursion limits, and safe archive handling are required to prevent memory exhaustion.

**Safety note:** Do not create or upload a large archive bomb. Keep the demonstration bounded to the challenge's local test artifact.

### 97. NoSQL Exfiltration

**Where:** Order-history or data endpoints that use NoSQL query filters.

**Steps:**
1. Log in and inspect your own order-history request.
2. Identify which request value controls the user/order filter.
3. In the local lab, test whether the API accepts a NoSQL operator object where it expects a simple value.
4. Check whether the response includes records belonging to another user.

**Why it works:** The application uses unvalidated client input directly in a NoSQL filter. An operator can broaden the query so it returns records beyond the current user's scope.

### 98. Passkey Bypass

**Where:** WebAuthn/passkey login flow for `passkey-user`.

**Steps:**
1. Register and use a passkey for your own test account first so you understand the normal browser flow.
2. Capture the authentication request and identify the challenge, credential, and verification response fields.
3. Trace what the server does with the verification result after the WebAuthn library processes it.
4. In the local challenge, test whether the application trusts the returned structure without enforcing the successful signature-verification result.
5. Complete the lab login as `passkey-user` without possessing that user's private key.

**Why it works:** The application does not correctly enforce the result of the cryptographic verification. The WebAuthn library can be functioning correctly while the application mishandles its output.

### 99. Passkey Hijack

**Where:** Passkey registration/enrollment flow.

**Steps:**
1. Register a passkey for your own test account and inspect the enrollment request.
2. Identify the account/credential association fields and determine which values are controlled by the client.
3. Inspect whether the server verifies that the authenticated user owns the account to which the new credential is being attached.
4. In the local challenge, test the ownership flaw using the seeded `passkey-user` account and then perform a normal passkey login with the newly enrolled credential.

**Why it works:** The application does not correctly authorize the association between an account and a newly registered passkey. A passkey must be bound to the authenticated account on the server side.

### 100. Reset Bjoern's Password

**Where:** Forgot Password for `bjoern@juice-sh.op`.

**Steps:**
1. Enter the internal Juice Shop account email, `bjoern@juice-sh.op`, and read the security question.
2. Research the public clues associated with Bjoern, paying attention to the historical detail mentioned by the challenge.
3. Work out the truthful answer in the form expected by the application.
4. Submit it through Forgot Password and complete the reset.

**Why it works:** The answer is hidden in public biographical or historical context rather than a technical system flaw. The historical twist is what distinguishes this internal account from Bjoern's separate OWASP account.

### 101. Reset Morty's Password

**Where:** Forgot Password for `morty@juice-sh.op` and the obfuscated clue in the application.

**Steps:**
1. Enter Morty's email and note the security question.
2. Find the obfuscated answer in the challenge's clues or exposed application content.
3. Identify the encoding or substitution method and decode the answer.
4. Submit the decoded answer through Forgot Password and complete the reset.

**Why it works:** The answer is not protected by strong cryptography; it is merely obscured. Obfuscation does not make a security-question answer secret.

### 102. Retrieve Blueprint

**Where:** Public product images/assets and product details.

**Steps:**
1. Identify the product associated with the blueprint challenge.
2. Inspect the product details, image URLs, and static asset references.
3. Look for a blueprint file stored alongside the product's public assets.
4. Request the file directly and verify that it is available without completing a purchase.

**Why it works:** The application stores a supposedly restricted product document in a public static directory. Hiding the link in the UI does not enforce an entitlement check.

### 103. Supply Chain Attack

**Where:** Developer backup dependencies, especially development dependencies, and Contact Us.

**Steps:**
1. Solve Forgotten Developer Backup and open `package.json.bak`.
2. Review both `dependencies` and `devDependencies`.
3. Research packages that could expose credentials or enable a dependency/supply-chain compromise.
4. Identify the original advisory, CVE, or other vulnerability identifier.
5. Submit the original report URL or exact identifier through Contact Us.

**Why it works:** A dependency creates a supply-chain risk that could expose development or deployment credentials. The challenge expects an identifiable report, not a generic warning about third-party packages.

### 104. Two Factor Authentication

**Where:** `wurstbrot@juice-sh.op` login and the user data returned by the application.

**Steps:**
1. Identify the target account through the Administration/user information.
2. Review the user data returned by the API and note that ordinary user listings omit the TOTP configuration.
3. Use the local challenge's SQL injection/data-disclosure path to identify the target's stored TOTP secret.
4. Add that secret to an authenticator app in the local lab and generate the current six-digit code.
5. Complete the login's second-factor prompt and verify the challenge.

**Why it works:** The application stores a TOTP secret that can be recovered through another data-exposure flaw. TOTP codes are generated from that shared secret and the current time.

### 105. Unsigned JWT

**Where:** Authenticated API requests with `Authorization: Bearer <token>`.

**Steps:**
1. Log in as an ordinary user and copy your own JWT.
2. Decode its header and payload locally.
3. In the lab, change the payload email to `jwtn3d@juice-sh.op` and change the header algorithm to `none`.
4. Use the unsigned token in the Authorization header of a request to the local application.
5. Confirm whether the server accepts the forged identity and marks the challenge solved.

**Why it works:** The application accepts a token without requiring a valid signature. A JWT's header and payload are not trustworthy unless the server validates the signature and algorithm correctly.

### 106. XXE DoS

**Where:** The XML parser reached through the legacy XML complaint/upload workflow.

**Steps:**
1. Solve Deprecated Interface to reach the XML-processing route.
2. Review how the XML parser handles entity declarations and expansion.
3. In your own isolated lab, use only a small, controlled proof that demonstrates the parser's unsafe entity behavior.
4. Observe the bounded response and challenge notification; do not send a recursive or high-expansion document that could exhaust a shared service.

**Why it works:** The parser permits entity expansion without adequate resource limits. Disabling external entities and limiting parser resources prevents this class of denial-of-service weakness.

### 107. Arbitrary File Write

**Where:** The vulnerable file/archive extraction or write functionality.

**Steps:**
1. Trace the application's upload and extraction workflow.
2. Inspect how archive paths or destination filenames are normalized.
3. In the local lab, identify the challenge's intended Legal Information file as the permitted proof target.
4. Demonstrate that the write operation can escape its intended directory and replace that challenge file.
5. Verify the changed content through the application, then restore the local lab state if needed.

**Why it works:** The application trusts a user-controlled destination path during a file write or archive extraction. The resulting path is not constrained to the intended upload directory.

**Safety note:** Restrict this to the disposable Juice Shop container. Do not test arbitrary file writes against a host operating system or unrelated service.

### 108. Forged Coupon

**Where:** Basket coupon field, old coupon backup, and the `z85` encoding implementation.

**Steps:**
1. Solve Forgotten Sales Backup and inspect the historical coupon examples.
2. Compare the coupon strings and identify the repeating encoded suffix pattern.
3. Inspect `package.json.bak` to identify the `z85` library used by the coupon feature.
4. Determine the coupon's underlying text structure, including the period identifier and discount value.
5. In your local lab, encode a valid coupon value with a discount of at least 80% using the same format.
6. Apply the coupon in the basket and complete checkout.

**Why it works:** The application uses reversible encoding as though it were a secure coupon-signing mechanism. Anyone who understands the format can construct a new discount value.

### 109. Forged Signed JWT

**Where:** JWT validation code, exposed signing/verification material, and authenticated API requests.

**Steps:**
1. Obtain a normal JWT from your own local account and inspect its header and claims.
2. Identify the algorithm and key format used by the application.
3. Inspect the publicly available verification material and the way the server chooses the verification key.
4. Test whether the implementation confuses key types or otherwise accepts an improperly constructed RSA-signed token.
5. Create a lab token whose email claim is `rsa_lord@juice-sh.op` and verify that the server accepts it.

**Why it works:** The JWT implementation mishandles signature verification or key selection. Unlike Unsigned JWT, this challenge expects a token that appears to use RSA signing but is accepted because of a verification flaw.

### 110. Imaginary Challenge

**Where:** Browser cookies and `PUT /rest/continue-code/apply/{code}`.

**Steps:**
1. Solve any ordinary challenge so the application creates its continuation cookie.
2. Inspect browser cookies and locate `continueCode`.
3. Inspect the exposed dependency backup and identify the Hashids library used for continuation codes.
4. Determine the local Hashids settings (salt, minimum length, and alphabet) from the application clues.
5. Encode the number `999` using those same settings.
6. Submit the resulting value to `/rest/continue-code/apply/{code}` using a PUT request.

**Why it works:** The challenge uses a predictable Hashids configuration to encode challenge numbers. Once the configuration is known, the supposedly obscure identifier can be generated.

### 111. Login Support Team

**Where:** Support-related files under `/ftp`, public support tooling clues, and the login page.

**Steps:**
1. Inspect `/ftp` for the support team's database or credential-management file.
2. Follow the application's references to the third-party tool used by support staff to retrieve their shared account password.
3. Use the local clues and exposed access-log material to determine the original support credentials.
4. Log in as `support@juice-sh.op` using the normal login process.

**Why it works:** The support team's account password is strong, but the process for distributing and retrieving it is weak. The challenge is about operational credential handling, not password guessing or SQL injection.

### 112. Multiple Likes

**Where:** Product reviews and the review-like API request.

**Steps:**
1. Log in and open a product with at least one review.
2. Like the same review once while watching the Network panel.
3. Identify the request that records the like.
4. Replay the same action at least two more times as the same user.
5. Confirm that the like count increases and the challenge is solved.

**Why it works:** The backend does not reliably enforce one like per user per review. Duplicate actions are accepted instead of being deduplicated.

### 113. Premium Paywall

**Where:** Frontend code and the hidden premium-content route.

**Steps:**
1. Inspect the frontend bundle for the premium challenge page and any encrypted or encoded route information.
2. Trace the encryption routine and identify the algorithm, key, and initialization parameters from the code.
3. Decode the hidden path locally rather than paying for anything.
4. Visit the resulting route on your own Juice Shop instance.

**Why it works:** The premium destination is hidden by client-side encryption/obfuscation, not protected by a real authorization check. The application ships enough information to recover the route.

### 114. SSRF

**Where:** Profile page → Gravatar URL field and the server-side image-fetch request.

**Steps:**
1. Solve the prerequisite SSTi challenge far enough to inspect the lab's challenge clues and files.
2. Open `/profile` and find the Gravatar URL field.
3. Enter a harmless public image URL and click Link Gravatar while watching the Network panel.
4. Observe that the browser sends a request to the Juice Shop server, which then fetches the supplied image URL itself.
5. Trace the local challenge clue to the specific internal path that the application expects to be requested through this server-side fetch mechanism.
6. Submit that URL through the Gravatar field and confirm the challenge.

**Why it works:** The server fetches a URL selected by the user. The application does not sufficiently restrict the destination, allowing a request to a resource that should only be reachable from the server itself.

**Scope note:** Use only the local challenge path. Do not point SSRF tests at real internal networks, cloud metadata services, or systems you do not own.

### 115. SSTi

**Where:** Profile page username field and the legacy server-side template.

**Steps:**
1. Log in and open `/profile`.
2. Set a normal username and note where it appears in the page.
3. Test a simple Pug expression such as `#{1+1}` in the username field.
4. If the displayed username becomes `2`, you have confirmed that the server evaluates template expressions rather than treating the input as plain text.
5. For the full challenge, keep any further testing inside a disposable local container and use the challenge's own bounded execution path.

**Why it works:** Untrusted input is inserted into a server-side Pug template and evaluated. Template expressions should never be built by concatenating raw user-controlled values.

### 116. Successful RCE DoS

**Where:** The order-processing/deserialization path used by the RCE challenge.

**Steps:**
1. Identify the vulnerable processing route and the input field that is evaluated by the application.
2. Follow the local challenge's prerequisite steps to reach the execution context.
3. Use the challenge's finite, time-bounded proof rather than an infinite loop or unbounded expression.
4. Observe the temporary delay/timeout response and confirm that the challenge registers.

**Why it works:** The application executes attacker-controlled logic that consumes excessive processing time. The current challenge uses a bounded timeout so the lab can demonstrate the issue without leaving the service unavailable.

### 117. Video XSS

**Where:** `/promotion` and the promo video's WebVTT subtitle file.

**Steps:**
1. Open `http://localhost:3000/promotion`.
2. Inspect the page source and Network panel to identify the video and its subtitle track.
3. Locate the corresponding `.vtt` subtitle file under the public video assets.
4. Inspect how subtitle text is inserted into the page and identify the vulnerable context.
5. In the local lab, place the XSS proof string in the subtitle content and revisit the promotion page so the modified track is rendered.

**Why it works:** The page renders subtitle content in an unsafe context. Text that should be displayed as captions is interpreted as markup/script content.

### 118. Wallet Depletion

**Where:** Account → Orders & Payment → Digital Wallet and its test wallet contract.

**Steps:**
1. Open the Digital Wallet page and inspect the contract address and the deposit/withdraw interaction code.
2. Review the contract's withdrawal logic and identify whether it sends funds before updating the user's recorded balance.
3. Understand the reentrancy risk: an external call can re-enter the withdrawal function before the original call updates state.
4. Validate the issue only with a local simulator or a disposable testnet wallet containing no real funds.
5. Confirm that the contract's accounting can be made to withdraw more than the test balance deposited.

**Why it works:** The contract is vulnerable to reentrancy. The balance/state update is not performed safely before control is handed to an external contract. A safer implementation follows checks-effects-interactions and uses an appropriate reentrancy guard.

**Safety note:** Never connect a mainnet wallet or use real funds for this exercise. Use a disposable local/test wallet only.

---

## Important corrections to the original draft

1. **Deprecated Interface** is reached through the old XML complaint upload workflow; do not describe it only as a direct `/b2b/v2/orders` request.
2. **CAPTCHA Bypass** is described in the current challenge index as 10 or more submissions within 10 seconds. Some older test material uses a different timing window, so follow your local Score Board.
3. **Mass Dispel** requires Shift-clicking the notification close button.
4. **Missing Encoding** is caused by literal `#` characters in the cat image filename; encode them as `%23`.
5. **Reflected XSS** uses the `id` parameter on the order-tracking page, not an arbitrary redirect parameter.
6. **GDPR Data Erasure** means logging in as the already-erased Chris account.
7. **Email Leak** uses the `callback` parameter on `/rest/user/whoami` to trigger a JSONP-style response.
8. **Extra Language** uses `/i18n/`; the documented hidden locale is `tlh_AA`.
9. **Easter Egg** is recovered through the file/Poison Null Byte path; **Nested Easter Egg** is the Base64-plus-ROT13 decoding task.
10. **Ephemeral Accountant** requires a synthetic row via SQL `UNION SELECT`; a simple email followed by a SQL comment is not enough.
11. **GDPR Data Theft** is based on an email-obfuscation collision in the data-export workflow, not merely changing a user ID on a generic export endpoint.
12. **NoSQL DoS** is a deliberately capped sleep behavior in the review endpoint. Use the bounded local challenge, not a high-load request.
13. **NFT Takeover** is based on exposed wallet recovery material in the app's own content, not necessarily an arbitrary smart-contract flaw.
14. **Wallet Depletion** demonstrates a reentrancy flaw. Use test funds only.

## Reference links

1. [Official OWASP Juice Shop challenge catalogue](https://juice-shop.github.io/tab_challenges.html)
2. [Official companion guide — challenge hunting](https://pwning.owasp-juice.shop/companion-guide/latest/part2/README.html)
3. [Official companion guide — solution appendix](https://pwning.owasp-juice.shop/companion-guide/undefined/appendix/solutions.html)
4. [Official OWASP Juice Shop project page](https://owasp.github.io/www-project-juice-shop/)

**Final reminder:** The guide is a learning aid, not a substitute for checking the exact request/response behavior in your own build. When a route or field differs, capture a normal request, inspect the server response, and let the Score Board tell you whether the challenge was actually completed.
