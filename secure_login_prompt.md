ROLE
You are a senior Python developer who specialises in application security.

CONTEXT
I am building the login step of a web application. User emails and password
hashes are stored in an SQLite database. The login page is on the public
internet, so assume attackers will try password guessing, SQL injection and
finding out which emails are registered.

TASK
Write a secure login validation function in Python 3.10+:

validate_login(email: str, password: str, client_ip: str | None = None,
               db_path: str = "users.db") -> dict

It returns {"success": bool, "message": str} and never raises. The server
supplies client_ip, never the user. Also write helpers to create the database
and register a user. Registration raises ValueError for invalid input or a
duplicate email.

REQUIREMENTS

1. Input validation
- Reject non-string, empty or whitespace-only values. Never trim passwords.
- Trim and lower-case the email, validate it with a regex, maximum 254
  characters.
- Require at least 8 characters when registering a password.
- Reject passwords with null bytes or over 72 bytes in UTF-8 (bcrypt's limit).
- Validate client_ip with the ipaddress module and use its standard form.
- Invalid input returns a validation message and is not counted as a failed
  attempt.

2. Password hashing and security
- Hash passwords with bcrypt using 12 salt rounds at registration.
- At login, verify with bcrypt.checkpw against the stored hash. Do not create
  a new hash and compare the two.
- Never store or log plain-text passwords. Hard-code no secrets.
- Use parameterised SQL queries only.
- Give the same message for an unknown email and a wrong password, and run a
  dummy bcrypt check for unknown emails to reduce timing differences.

3. Rate limiting
- Block after 5 failures within 15 minutes for the same email and IP. With no
  IP, apply this limit to the email alone.
- Also block after 20 failures within 15 minutes from one IP, or 50 for one
  email.
- A block lasts 15 minutes from the failure that triggered it, even if older
  failures expire in the meantime.
- Record each attempt in a database transaction before checking the password,
  so parallel requests cannot bypass the limits. Attempts still being checked
  count as failures.
- Failures older than 15 minutes do not count towards a new block. Delete
  records once they can no longer affect a block.
- Blocked attempts are not recorded and do not extend the block.
- A successful login is not counted as a failure. It clears the failures for
  that email and IP, or all failures for that email if there is no IP.

4. Error handling
- Use try/except for database errors, corrupted hashes and other unexpected
  errors.
- Deny access on any error. Show a generic message, never a stack trace.
- A corrupted hash returns the same message as a wrong password, so it does
  not reveal that the account exists.
- A missing database must cause an error at login, not be created.
- Log the error type only.

5. Code style
- Follow PEP 8 and use type hints.
- Give every function in the application code a docstring with parameter
  types, return values and exceptions.
- Use named constants instead of magic numbers, and keep functions short.

OUT OF SCOPE
HTTPS, session management and CSRF protection are handled by the web
framework.

EXPECTED BEHAVIOUR
- Correct email and password: success.
- Wrong password or unknown email: "Invalid email or password."
- Email "abc@" or an empty password: an input validation message.
- A 6th attempt after 5 failures, even with the correct password: "Too many
  attempts. Try again later."
- The correct password 15 minutes after the 5th failure: success.
- Database unavailable: "Unable to process the request."

OUTPUT
1. Complete, runnable code, with the install command.
2. A short usage example.
3. Unit tests for every case above.
4. Assumptions and limitations, including the out-of-scope items, deliberate
   account lockout by attackers, remaining timing differences, duplicate-email
   disclosure at registration and the limits of SQLite.

Before answering, check your code against every requirement and fix any gaps.
If you can run code, run the tests and report the real results.