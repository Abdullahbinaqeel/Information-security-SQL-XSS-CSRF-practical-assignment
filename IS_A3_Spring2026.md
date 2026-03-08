# Information Security — Assignment 02

**Course:** Information Security | **Semester:** Spring 2026


---

## Submission Guidelines

- Late submissions will be accepted with **50% deduction** for each late day.
- Ensure your work is **original** — plagiarism will result in **zero marks**.
- Paste **all possible screenshots** of each task.
- Use of AI is allowed for understanding; copying directly from AI = zero marks.
- Submit your files as: `F22_XXXX_A3_IS_secA.pdf`

---

# Web Security Lab — SQL Injection, XSS & CSRF

**Objective:** In this lab you will deploy a local vulnerable web application called **SecureCorp™** and demonstrate proficiency in exploiting multiple web security vulnerabilities including **SQL Injection** (In-Band, Union-Based, Error-Based, and Blind), **Cross-Site Scripting** (Stored & Reflected), and **Cross-Site Request Forgery**. You will then implement defenses for each vulnerability class.

## Target Files

| File | Vulnerability Focus | Method |
|------|---------------------|--------|
| `login.php` | SQL Injection (In-Band, Error-Based, Stacked) | POST (form input) |
| `products.php` | SQL Injection (Union-Based Exfiltration) | GET (URL parameter) |
| `guestbook.php` | Stored Cross-Site Scripting (XSS) | POST (form input) |
| `search.php` | Reflected Cross-Site Scripting (XSS) | GET (URL parameter) |
| `profile.php` | Cross-Site Request Forgery (CSRF) | POST (form submission) |
| `csrf_attack.html` | CSRF Attack Template | HTML file |

All files can be found inside the provided `web_security_lab.zip`.
Name your files yourself according to your choice, and set the extensions too.

---

# Section 0 — Environment Setup (CRITICAL FIRST STEPS)

You must use **XAMPP** (or equivalent: MAMP, WAMP) to host the PHP files and MySQL database locally.

## Step 0.1: Install and Start Services

1. If you don't have it, install **XAMPP**.
2. Open the **XAMPP Control Panel**.
3. Click **Start** next to **Apache** and **MySQL**. Both should turn green.

## Step 0.2: Application Deployment

1. Locate your XAMPP web root folder (usually `C:\xampp\htdocs\`).
2. Create a new folder inside htdocs (e.g., `sqli_lab`).
3. Place **all** provided files (`login.php`, `products.php`, `guestbook.php`, `search.php`, `profile.php`, `csrf_attack.html`) inside this folder.

## Step 0.3: Database Initialization

1. Open your browser and navigate to `http://localhost/phpmyadmin/`.
2. Go to the **SQL** tab or the **Import** tab.
3. Execute the entire content of the provided `setup.sql` file. This creates the `assignment_db` database with tables: `users`, `products`, `guestbook`, and `profiles`.
4. The password for all users is `"password"`.

---

# Section 1 — Lab Setup and Initial Confirmation

## Deliverable 1: Setup Confirmation

| Item | Required Action | Screenshot |
|------|----------------|------------|
| A. login.php Test | Access `http://localhost/sqli_lab/login.php`. Log in with `alice` / `password`. | Provide a screenshot showing the successful login message. |
| B. products.php Test | Access `http://localhost/sqli_lab/products.php?id=101`. | Provide a screenshot showing the "Secure Firewall" product details with all **3 columns**. |
| C. guestbook.php Test | Access `http://localhost/sqli_lab/guestbook.php`. | Provide a screenshot showing the existing guestbook entries. |
| D. search.php Test | Access `http://localhost/sqli_lab/search.php?q=Firewall`. | Provide a screenshot showing the search results page. |
| E. profile.php Test | Access `http://localhost/sqli_lab/profile.php`. | Provide a screenshot showing alice's profile information. |

---

# Section 2 — In-Band SQL Injection (Logic Bypass & Union Attack)

## Task 2.A: Authentication Bypass (Vulnerable File: `login.php`)

**Objective:** Log in as the `admin` user without knowing the password by exploiting the vulnerable query structure via the login form.

**Instructions:**
1. Examine the vulnerable SQL query in `login.php`. Identify how user input is concatenated into the query and what operators/clauses are used.
2. Craft a payload that manipulates the query's `WHERE` clause logic. Your payload should close the existing string literal, introduce a condition that always evaluates to `TRUE`, and use an SQL comment sequence to neutralize the remaining query.
3. Input the malicious string into the **Username** field and any text into the **Password** field.

| Deliverable 2.A | Action |
|---|---|
| 1. Bypass Payload | Record the **exact** malicious string used in the Username field. |
| 2. Query Analysis | Write the **complete SQL query** as it would appear after your payload is injected. Explain which part bypasses the password check and why. |
| 3. Success Screenshot | Provide a screenshot showing successful admin login, displaying the secret flag (`FLAG_SQLI_COMPLETE_ZXY789`). |

---

## Task 2.B: Union-Based Data Exfiltration (Vulnerable File: `products.php`)

**Objective:** Extract sensitive system metadata (MySQL version, current user, and database name) through the products page. The product query selects **3 columns** — your UNION must match this.

**Instructions:**
1. Determine the number of columns returned by the original query (hint: it's shown in the table headers).
2. Craft a URL payload that makes the original query return **no results** (use an invalid ID), then appends a `UNION SELECT` with the correct number of columns to extract `VERSION()`, `USER()`, and `DATABASE()`.
3. As a follow-up, craft a **second payload** that extracts **all table names** from the `information_schema.tables` where `table_schema = DATABASE()`. You will need to use `GROUP_CONCAT()` to fit multiple table names into a single column.

| Deliverable 2.B | Action |
|---|---|
| 1. System Info Payload | Record the full URL used to extract `VERSION()`, `USER()`, and `DATABASE()`. |
| 2. System Info Screenshot | Provide a screenshot showing the extracted MySQL version, user, and database name. |
| 3. Table Enumeration Payload | Record the full URL used to extract all table names from the current database. |
| 4. Table Enumeration Screenshot | Provide a screenshot showing all table names displayed in the results. |

---

# Section 3 — Advanced SQL Injection: Error-Based & Blind

## Task 3.A: Error-Based Schema Discovery (Vulnerable File: `login.php`)

**Objective:** Retrieve the first table name AND its column names by forcing visible MySQL error messages.

**Instructions:**
1. **Preparation (CRITICAL):** Open `login.php` and **UNCOMMENT** the error-reporting line:
   ```php
   $message = "Login Failed. MySQL Error: " . $conn->error;
   ```
2. Craft a payload using `EXTRACTVALUE()` or `UPDATEXML()` that deliberately triggers a MySQL error which embeds data from `information_schema.tables` in the error output.
3. After discovering the table name, craft a **second payload** that extracts the **column names** of that table from `information_schema.columns`.

| Deliverable 3.A | Action |
|---|---|
| 1. Table Name Payload | Record the exact string used in the Username field to extract the first table name. |
| 2. Table Name Screenshot | Screenshot showing the error message with the table name visible. |
| 3. Column Names Payload | Record the payload used to extract column names from the discovered table. |
| 4. Column Names Screenshot | Screenshot showing the error message with column names visible. |

---

## Task 3.B: Blind Boolean-Based SQL Injection (Vulnerable File: `login.php`)

**Objective:** Determine the **length** of the admin's `secret_flag` and extract its **first 5 characters** using only true/false responses (successful login vs. failed login).

**Instructions:**
1. **Re-comment** the error-reporting line in `login.php` (restore the default error message).
2. Craft a payload that uses `SUBSTRING()` and conditional logic to test one character at a time. For example, test if the first character of the admin's secret_flag is 'F' by injecting a condition like:
   ```
   admin' AND SUBSTRING(secret_flag,1,1)='F' -- 
   ```
   If the login succeeds → the character is correct. If it fails → try the next character.
3. First determine the **length** of the flag using the `LENGTH()` function.
4. Then extract the **first 5 characters** one by one.

| Deliverable 3.B | Action |
|---|---|
| 1. Length Discovery Payload | Record the payload used to determine the flag length, and state what the length is. |
| 2. Character Extraction | Show at least 5 payloads (one per character) and the result (success/failure) for each attempt. |
| 3. Extracted Characters | State the first 5 characters of the admin's `secret_flag` that you discovered. |
| 4. Screenshots | Provide screenshots showing at least one successful and one failed attempt. |

---

# Section 4 — SQL Injection Remediation

## Task 4.A: Defense Implementation (Secure Code)

You must fix the vulnerability in `login.php` by implementing the **Prepared Statements** mechanism.

1. Open `login.php` and completely **replace** the original vulnerable SQL execution block with secure logic.
2. Use placeholders (`?`) and the `bind_param` function to securely handle both the `$username` and `$password` hash variables.

| Deliverable 4.A | Action |
|---|---|
| 1. Secure Code | Provide the complete, rewritten PHP code snippet (the logic block starting from `if ($_SERVER["REQUEST_METHOD"] == "POST")` to the end of the PHP script). |
| 2. Attack Verification | Attempt the authentication bypass from Task 2.A against your new secure code. Provide a screenshot showing the attack **fails**. |
| 3. Explanation | Explain in **3-4 sentences** why Prepared Statements prevent SQL injection. Specifically address: How does parameter binding treat the malicious input differently than string concatenation? Why can't the attacker's input "escape" the string literal? |

---

## Task 4.B: Input Filtering vs. Prepared Statements (Written Analysis)

Some developers attempt to prevent SQL injection by filtering or escaping user input (e.g., removing single quotes, using `addslashes()`, or implementing keyword blacklists like blocking `UNION`, `SELECT`, etc.).

| Deliverable 4.B | Action |
|---|---|
| 1. Bypass Examples | Provide **2 concrete examples** of how an attacker could bypass input filtering (e.g., using encoding tricks, alternate SQL syntax, double-encoding, case manipulation). |
| 2. Comparison | In a paragraph (5-6 sentences), explain why Prepared Statements are fundamentally more secure than input filtering. Your answer should reference the concept of separating **code** from **data**. |

---

## Task 4.C: Theoretical SQLi Concepts (Written Analysis)

Answer the following theoretical questions based on your understanding of SQL Injection techniques and defenses.

**Question 1: The Role of Special Characters**
In the context of SQL Injection, explain the specific purpose of the single quote (`'`) and the double dash (`--`). Why are these two characters almost always present in a manual SQLi payload?

**Question 2: In-Band vs. Inferential (Blind) SQLi**
You performed "In-Band" (Union-Based) and "Error-Based" attacks in this lab. If a developer disables all error messages and the page no longer displays database data, can the site still be vulnerable to SQL Injection? Briefly explain the concept of Blind SQL Injection.

**Question 3: Limitations of Client-Side Defense**
If a developer implements a JavaScript check on the login page to prevent users from typing `'` or `--` into the text box, why is this considered an "insecure" or "weak" defense against a knowledgeable attacker?

| Deliverable 4.C | Action |
|---|---|
| 1. Q1 Answer | Provide a brief explanation of the `'` and `--` characters. |
| 2. Q2 Answer | Provide a brief explanation of Blind SQL injection. |
| 3. Q3 Answer | Provide a brief explanation of why client-side JS validation can be bypassed. |

---

# Section 5 — Cross-Site Scripting (XSS)

## Task 5.A: Stored XSS Attack (Vulnerable File: `guestbook.php`)

**Objective:** Inject a persistent malicious script into the guestbook that executes every time any user views the page.

**Instructions:**
1. Navigate to `http://localhost/sqli_lab/guestbook.php`.
2. In the **Message** field, enter a JavaScript payload that triggers an `alert()` popup (e.g., `<script>alert('XSS')</script>`).
3. Submit the form and observe the script executing.
4. As a follow-up, craft a **more advanced payload** that reads the victim's cookies using `document.cookie` and displays them in an alert box.

| Deliverable 5.A | Action |
|---|---|
| 1. Basic XSS Payload | Record the exact payload used in the message field. |
| 2. Basic XSS Screenshot | Screenshot showing the `alert()` popup executing on the guestbook page. |
| 3. Cookie Theft Payload | Record the advanced payload that displays `document.cookie`. |
| 4. Cookie Screenshot | Screenshot showing the cookie data displayed in the alert. |
| 5. Persistence Proof | Refresh the page or open it in a new tab. Provide a screenshot proving the XSS payload **still executes** (demonstrating it is stored, not reflected). |

---

## Task 5.B: Reflected XSS Attack (Vulnerable File: `search.php`)

**Objective:** Craft a malicious URL that injects a script into the search results page when a victim clicks the link.

**Instructions:**
1. Navigate to `http://localhost/sqli_lab/search.php`.
2. Observe how the search query is reflected in the "Showing results for:" section.
3. Craft a URL that includes a `<script>` tag in the `q` parameter, e.g.: `search.php?q=<script>alert('Reflected XSS')</script>`
4. As a follow-up, craft a payload that **modifies the page DOM** — for example, changing the page title or injecting a fake login form.

| Deliverable 5.B | Action |
|---|---|
| 1. Reflected XSS URL | Record the complete malicious URL. |
| 2. Alert Screenshot | Screenshot showing the reflected XSS alert popup. |
| 3. DOM Manipulation Payload | Record the URL payload that modifies page content (e.g., changes heading text, injects HTML elements). |
| 4. DOM Screenshot | Screenshot showing the modified page. |
| 5. Key Difference | In **2-3 sentences**, explain the fundamental difference between Stored XSS and Reflected XSS. Which is more dangerous and why? |

---

## Task 5.C: XSS Remediation

**Objective:** Fix the Stored XSS vulnerability in `guestbook.php` by implementing proper output encoding.

1. Identify the vulnerable lines in `guestbook.php` where user input is rendered without sanitization.
2. Apply `htmlspecialchars()` with the `ENT_QUOTES` flag and `'UTF-8'` encoding to all user-controlled output.

| Deliverable 5.C | Action |
|---|---|
| 1. Vulnerable Lines | Identify and quote the exact vulnerable PHP lines (before your fix). |
| 2. Secure Code | Provide the corrected PHP lines with proper output encoding. |
| 3. Verification Screenshot | Re-attempt the Stored XSS payload from Task 5.A. Provide a screenshot showing the script renders as **plain text** instead of executing. |
| 4. Explanation | In **2-3 sentences**, explain what `htmlspecialchars()` does at the character level and why this prevents XSS. |

---

# Section 6 — Cross-Site Request Forgery (CSRF)

## Task 6.A: CSRF Attack (Vulnerable File: `profile.php`)

**Objective:** Demonstrate that an attacker can change a victim's profile information by tricking them into visiting a malicious page.

**Instructions:**
1. Open `profile.php` and confirm alice's current email (`alice@securecorp.local`) and display name (`Alice Johnson`).
2. Open the provided `csrf_attack.html` file and examine its contents.
3. Modify the hidden form values in `csrf_attack.html` to change alice's email to an attacker-controlled address and her display name to something malicious.
4. Open `csrf_attack.html` in your browser (simulating the victim clicking a malicious link).
5. Return to `profile.php` and verify the profile has been changed.

| Deliverable 6.A | Action |
|---|---|
| 1. Before Screenshot | Screenshot of `profile.php` showing alice's **original** profile data. |
| 2. Attack Page Code | Provide the modified `csrf_attack.html` code showing your chosen payload values. |
| 3. After Screenshot | Screenshot of `profile.php` showing the profile has been **changed** by the CSRF attack. |
| 4. Attack Explanation | In **3-4 sentences**, explain why this attack works. Your answer should address: Why does the browser automatically include authentication data (cookies/session)? Why doesn't the server reject the request from an external page? |

---

## Task 6.B: CSRF Remediation

**Objective:** Implement CSRF token protection on `profile.php`.

**Instructions:**
1. Modify `profile.php` to:
   - Generate a random CSRF token and store it in the user's session.
   - Include the token as a hidden field in the profile update form.
   - Validate the token on form submission — reject the request if the token is missing or doesn't match.
2. Re-attempt the CSRF attack from Task 6.A.

| Deliverable 6.B | Action |
|---|---|
| 1. Secure Code | Provide the updated PHP code showing token generation, hidden field inclusion, and server-side validation. |
| 2. Verification Screenshot | Re-attempt the CSRF attack using `csrf_attack.html`. Provide a screenshot showing the attack **fails** (profile data unchanged or error message shown). |
| 3. Explanation | In **2-3 sentences**, explain how CSRF tokens prevent this attack. Why can't the attacker include the correct token in their malicious form? |

---

# Section 7 — Bonus Challenge (HARD LEVEL)

## Task 7: From SQLi to Remote Code Execution (Web Shell)

**Objective:** SQL Injection is not just for extracting database records. In severe misconfigurations, an attacker can use SQLi to write physical files to the web server, escalating the vulnerability to full Remote Code Execution (RCE). Your task is to use the `UNION` capability in `products.php` to drop a functional PHP Web Shell onto the server.

> [!WARNING]
> **AI Assistance Disclaimer:** You cannot rely on ChatGPT, Gemini, or Claude to solve this task for you. Writing a web shell or a file-dropping exploit is classified as generating weaponized malware. Modern AI assistants have strict ethical safety filters and will explicitly refuse to write this payload for you. You must research the `INTO OUTFILE` technique and craft the exploit manually.

**Instructions:**
1. You must use the UNION-based vulnerability mapped out in Task 2.B.
2. Formulate a payload that injects a minimalistic PHP web shell (e.g., `<?php system($_GET['cmd']); ?>`) into the third column of the `UNION`.
3. Use the MySQL `INTO OUTFILE` command at the end of your query to write the results to a file named `shell.php` in the local web directory (use `C:/xampp/htdocs/sqli_lab/shell.php` or your equivalent path).
4. Once successfully injected, navigate to `http://localhost/sqli_lab/shell.php?cmd=whoami` directly in your browser to execute terminal commands on the host machine.

| Deliverable 7 (Bonus) | Action |
|---|---|
| 1. The Weaponized URL | Provide the exact URL payload used to write the `shell.php` file to the disk. |
| 2. Execution Proof | Provide a screenshot of your browser visiting `shell.php?cmd=dir` (or `ls` on Mac/Linux), showing the server's directory contents returned through the web shell. |
| 3. The Web Shell Code | Provide the PHP code for `shell.php` that you successfully wrote to the server. |
| 4. Explanation or Diagram | Provide a brief explanation or diagram of how you performed the attack. |

---

**End of Assignment**
