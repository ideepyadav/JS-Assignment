# 📘 JS-Assignment (Fundamentals of Web Design - Assignment 4)

## 👤 Student Details
- **Name:** Deepender Kumar  
- **Email:** deependrayadav637884@gmail.com  

---

## 📌 Assignment Overview
This repository contains solutions to 6 JavaScript problems.  
All solutions follow the constraints:
- Input using `prompt()`
- Output using `alert()`
- No hardcoding
- Only basic JavaScript concepts used

---

## 📂 Files Included
- `q1.js` → Digit Gatekeeper  
- `q2.js` → Roll-Seed Lock  
- `q3.js` → Mirror Corridor  
- `q4.js` → Fare Calculator  
- `q5.js` → Skipping Numbers  
- `q6.js` → Contest Score Judge  

---

## 🧠 Approach & Complexity

### ✅ Q1: Digit Gatekeeper
**Approach:**
- Loop from L to R
- Check:
  - Divisible by K
  - No digit 0
  - Sum of digits is prime

**Complexity:**  
- Time: `O(n * d)`  
- Space: `O(1)`

---

### ✅ Q2: Roll-Seed Lock
**Approach:**
- Perform 3 transformations:
  - Even → n/2 + seed
  - Odd → n*3 - seed
- Check:
  - 3-digit number
  - Middle digit = seed

**Complexity:**  
- Time: `O(1)`  
- Space: `O(1)`

---

### ✅ Q3: Mirror Corridor
**Approach:**
- Try X from 0 to 100000
- Check:
  - (N + X) is palindrome
  - Divisible by K

**Complexity:**  
- Time: `O(100000 * d)`  
- Space: `O(1)`

---

### ✅ Q4: Fare Calculator
**Approach:**
- Apply rules step-by-step:
  1. Base + distance cost
  2. Late penalty
  3. Distance bonus
  4. Seed adjustment
  5. Round to nearest multiple of 5

**Complexity:**  
- Time: `O(1)`  
- Space: `O(1)`

---

### ✅ Q5: Skipping Numbers
**Approach:**
- Keep adding numbers from 1 onward
- Skip numbers divisible by (seed + 2)
- Stop when sum ≥ N

**Complexity:**  
- Time: `O(m)`  
- Space: `O(1)`

---

### ✅ Q6: Contest Score Judge
**Approach:**
- Calculate score = 3a + b - 2c
- Apply rules:
  - No negative score
  - Deduct 10 if total attempts > 50
- Decide PASS / FAIL

**Complexity:**  
- Time: `O(1)`  
- Space: `O(1)`

---

## 🚀 How to Run
1. Open browser console or use any JS environment
2. Copy code from a file
3. Run it
4. Enter input when prompted

---

## ✅ Notes
- All edge cases handled
- Follows assignment constraints strictly
- Clean and readable code

---

## 📎 Submission Ready ✔