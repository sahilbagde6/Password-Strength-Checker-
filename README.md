# Password-Strength-Checker-
Python-based password strength checker

import re

def check_password_strength(password):
    strength = 0
    remarks = ""

    # Check length
    if len(password) >= 8:
        strength += 1
    if re.search(r"[A-Z]", password):
        strength += 1
    if re.search(r"[a-z]", password):
        strength += 1
    if re.search(r"[0-9]", password):
        strength += 1
    if re.search(r"[!@#$%^&*(),.?\":{}|<>]", password):
        strength += 1

    # Remarks
    if strength <= 2:
        remarks = "Weak ❌"
    elif strength == 3:
        remarks = "Moderate ⚠️"
    elif strength >= 4:
        remarks = "Strong ✅"

    return strength, remarks


if __name__ == "__main__":
    pwd = input("Enter your password: ")
    score, remark = check_password_strength(pwd)
    print(f"Password Strength: {score}/5 → {remark}")
