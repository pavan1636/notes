# CONCEPT 017 — What is Password Hashing?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Password hashing converts a plain-text password into a fixed-length
string using a one-way cryptographic function. Once hashed, the
original password can never be reversed or decrypted.
In our project: Bcrypt (via bcryptjs npm package)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of making a smoothie:
  Hashing = You blend ingredients into a liquid smoothie.
    You can taste it to verify, but you can never un-blend
    the liquid back into the original pieces.
  Salting = Adding a unique spice before blending.
    Even if two people use the same ingredients, their
    smoothies taste different because of the unique spice.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. Hashing is ONE-WAY — you cannot reverse a hash back to the password
  2. Bcrypt adds a SALT (random string) so identical passwords produce different hashes
  3. Bcrypt is intentionally SLOW to stop brute-force attacks

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS (BCRYPT)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Registration:
    1. User submits password: "password123"
    2. Backend generates a salt: bcrypt.genSalt(10)
    3. Backend hashes: bcrypt.hash(password, salt)
    4. Stores hash in users.password_hash column

                  [ Salt ] (randomly generated)
                      +
  [ Password ] ---> [ Bcrypt ] ---> [ Hashed Password ]
  (plain text)      (10 rounds)    (stored in database)

  Login:
    1. User enters password: "password123"
    2. Backend fetches stored password_hash from DB
    3. Backend runs: bcrypt.compare(input, storedHash)
    4. If match → access granted. If not → rejected.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HASH STRUCTURE BREAKDOWN
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  A stored Bcrypt hash looks like:
  $2a$10$vI8aWBmW3fIDwgA43f7KBO61KROO9.2UT8Q7K.oP1gU8h9Wq1S6kG
   \_/\_/\______________________/\___________________________/
    |  |            |                         |
   Alg Cost       Salt                    Hash Value

  $2a$ = Bcrypt algorithm version
  $10$ = Work factor (2^10 = 1024 iterations)
  Next 22 chars = The salt value
  Remaining chars = The output hash digest

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location: tracksphere/backend/src/app.js
  Library:       bcryptjs (npm)
  Salt rounds:   10
  Storage:       users.password_hash column in PostgreSQL
  Used in:       POST /api/auth/register and POST /api/auth/login

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"Encryption is two-way — data can be decrypted with a key.
Hashing is one-way — you can never reverse it. We use Bcrypt
for passwords because it is intentionally slow and resource-intensive,
which mitigates brute-force and rainbow table attacks. It handles
salting automatically, generating unique hashes even for identical
passwords. This ensures that if our database is compromised, user
credentials remain secure and we stay GDPR-compliant."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Using fast algorithms like MD5 or SHA-256 for passwords
✅ These are designed for checksums, not security. An attacker
   can compute billions of MD5 hashes per second. Use Bcrypt.

❌ Printing passwords in logs (console.log(req.body))
✅ This leaks credentials in backend service logs.
   Always sanitize logs to exclude password fields.
