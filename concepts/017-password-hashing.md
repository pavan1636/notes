# Password Hashing & Bcrypt

### 1. What is it?
Password hashing is the practice of converting a plain-text password into a fixed-length string of characters (a hash) using a cryptographic one-way function. Once hashed, the original password cannot be mathematically reversed or decrypted.

---

### 2. Simple Analogy
Imagine writing down a secret recipe, putting it into a blender, and blending it into a liquid smoothie.
- **Hashing:** You can drink the smoothie and verify its taste, but you can never un-blend the liquid back into the original dry ingredients or pieces of paper.
- **Salting:** Adding a pinch of a highly unique spice (salt) to the blender before blending. Even if two people use the exact same ingredients, their smoothies will taste different because of the unique spice, preventing someone from matching them by appearance alone.

---

### 3. Why We Use It
- **Credential Protection:** If a database is breached or leaked (a common target for security exploits), the attackers only see hashed strings (e.g. `$2a$10$X87eW...`). They cannot use these hashes directly to log in to other websites.
- **GDPR compliance:** Storing plain-text passwords violates European data protection regulations (GDPR), which is a key hiring criteria for software and cloud companies in Ireland.
- **Zero-knowledge principle:** The system should authenticate users without ever knowing or keeping record of their actual passwords.

---

### 4. How It Works (Bcrypt Algorithm)
Bcrypt is a slow hashing algorithm designed specifically for passwords. It is key to security because it defends against brute-force attacks by using two concepts:
1. **Salt:** A random string appended to the password before hashing. This makes the hash unique, even if two users choose the exact same password (like `password123`).
2. **Work Factor / Cost:** Controls how much CPU time is required to compute a single hash (e.g. `10` rounds). This makes it computationally expensive for hackers to test millions of passwords per second.

```
                  [ Salt ] (Randomly generated)
                      +
[ Password ] ---> [ Bcrypt ] ---> [ Hashed Password ] 
(plain text)       (10 rounds)    (stored in database)
```

During Login:
1. User enters password: `password123`.
2. Backend queries DB for the user's `password_hash` (which contains the salt inside it).
3. Backend hashes the user's input password with the stored salt.
4. If the new hash matches the stored hash, access is granted.

---

### 5. Hash Structure Breakdown
A typical Bcrypt hash stored in the DB looks like:
```
$2a$10$vI8aWBmW3fIDwgA43f7KBO61KROO9.2UT8Q7K.oP1gU8h9Wq1S6kG
 \_/\_/\______________________/\___________________________/
  |  |            |                         |
Alg Cost        Salt                     Hash Value
```
- `$2a$`: Identifies the Bcrypt algorithm version.
- `$10$`: The work factor (cost) parameter (2^10 = 1024 iterations).
- `vI8aWBmW3fIDwgA43f7KBO`: The 22-character salt value.
- `61KROO9.2UT8Q7K.oP1gU8h9Wq1S6kG`: The remaining characters represent the output hash digest.

---

### 6. Interview Answer (for SRE/DevOps Roles in Ireland)
> **Question:** "What is the difference between encryption and hashing, and why do we use Bcrypt for passwords?"
>
> **Answer:** "Encryption is a two-way function designed to hide data but allow it to be decrypted back to plain text using a cryptographic key. Hashing is a one-way function designed to generate a fixed-size signature of data that can never be reversed. We use Bcrypt for passwords because it is specifically designed to be slow and resource-intensive, which directly mitigates brute-force and rainbow table attacks. It automatically handles salting, generating unique hashes for identical passwords, ensuring that even if our PostgreSQL database is compromised, user credentials remain secure and we remain GDPR-compliant."

---

### 7. Common Mistakes
- **Using Fast Hashing Algorithms:** Algorithms like `MD5`, `SHA-1`, or `SHA-256` are designed for checksums and file verification. They are extremely fast. An attacker with a modern GPU can compute billions of MD5 hashes per second, making brute-force trivial. Always use key-stretching algorithms like `Bcrypt`, `Argon2`, or `PBKDF2`.
- **Storing Passwords in Logs:** Printing request payloads (e.g. `console.log(req.body)`) in backend service logs is a massive security leak. Always sanitize logs to exclude credential parameters.
