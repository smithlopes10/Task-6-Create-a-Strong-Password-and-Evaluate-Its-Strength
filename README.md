# Task-6-Create-a-Strong-Password-and-Evaluate-Its-Strength
Internship at Elevate Labs

---

## Objective
Understand what makes a password strong and test it against password strength tools like **PasswordMeter**.

---

## Step 1: Password Creation
I created multiple passwords with different levels of complexity:

1. **12345**  
2. **Password**  
3. **Pa$$word**  
4. **P@s$W0rd12**  
5. **admin**

---

## Step 2: Testing Passwords
I tested the above passwords using [passwordmeter.com](https://passwordmeter.com). Below are the results:

| Password    | Length | Score (%) | Feedback                                                                 |
|-------------|--------|-----------|--------------------------------------------------------------------------|
| 12345       | 5      | 4%        | Very weak, too short, only numbers, easily guessed.                       |
| Password    | 8      | 26%       | Common dictionary word, predictable, lacks numbers/symbols.               |
| Pa$$word    | 8      | 68%       | Strong (symbols & case mix), but still predictable.              |
| P@s$W0rd12  | 10     | 100%      | Very strong (upper, lower, numbers, symbols), good mix and length.             |
| admin       | 5      | 7%        | Extremely weak, common dictionary word, too short.                        |

---

## Step 3: Best Practices Learned
- Passwords should be at least **12–16 characters** long.  
- Mix **uppercase, lowercase, numbers, and symbols**.  
- Avoid common dictionary words (e.g., *password*, *admin*).  
- Avoid short numeric-only passwords.  
- Use a **password manager** to generate strong, random passwords.  

---

## Step 4: Common Password Attacks
- **Brute Force Attack**: Tries every possible combination. Short/simple passwords like `12345` are broken instantly.  
- **Dictionary Attack**: Uses common words like `password` or `admin`. These fail quickly.  
- **Hybrid Attack**: Combines dictionary words with symbols (e.g., `Pa$$word`). Still crackable if predictable.  
- **Credential Stuffing**: Attackers reuse leaked credentials. Strong + unique passwords prevent this.  

---

## Step 5: Summary
Password complexity directly impacts security:
- **Weak passwords** (e.g., `12345`, `admin`, `Password`) are easily cracked.  
- **Moderately strong passwords** (e.g., `Pa$$word`) are better but still vulnerable.  
- **Strong passwords** (e.g., `P@s$W0rd12`) resist brute force and dictionary attacks, especially if made longer.  

---

✅ Final Recommendation: Always use **16+ characters with uppercase, lowercase, numbers, and special symbols**. Avoid common patterns and reuse.
