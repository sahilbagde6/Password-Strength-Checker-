# Password Strength Checker

A small Python command-line demo that scores a password against five simple checks.

## Run

Requires Python 3. From this directory, run:

```sh
python Password-Strength-Checker.py
```

On some systems, use `python3` instead. Enter a sample value when prompted; the script prints a score from 0 to 5 and a Weak, Moderate, or Strong label.

## What the score means

The script awards one point for each of these checks:

- At least 8 characters
- At least one uppercase letter
- At least one lowercase letter
- At least one digit
- At least one character from its configured punctuation set

Scores of 0–2 are labeled Weak, 3 Moderate, and 4–5 Strong.

## Limitations and safe use

This is an educational heuristic, not a security audit. It does not measure actual guessability, check against known breached passwords, or account for common words and predictable patterns. A “Strong” result is not a guarantee that a password is safe.

Prefer a long, unique password or passphrase generated and stored by a reputable password manager. Do not enter a real password into this demo: terminal input is visible while typing, and the checker does not provide production-grade password assessment.
