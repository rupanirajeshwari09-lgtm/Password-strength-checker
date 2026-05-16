# Task 5: Password Strength Checker
# Using numpy, pandas, matplotlib, and regex (re)

import re
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# User input
password = input("Enter your password: ")

# Conditions
length_check = len(password) >= 8
number_check = bool(re.search(r"\d", password))
uppercase_check = bool(re.search(r"[A-Z]", password))
special_check = bool(re.search(r"[!@#$%^&*(),.?\":{}|<>]", password))

# Score calculation using numpy
checks = np.array([length_check, number_check, uppercase_check, special_check])
score = np.sum(checks)

# Password strength result
if score == 4:
    strength = "Strong Password"
else:
    strength = "Weak Password"

# Display results using pandas
results = pd.DataFrame({
    "Criteria": [
        "Minimum Length (8)",
        "Contains Number",
        "Contains Uppercase",
        "Contains Special Character"
    ],
    "Status": checks
})

print("\nPassword Check Report:")
print(results)

print(f"\nPassword Strength: {strength}")

# Visualization using matplotlib
labels = ["Passed", "Failed"]
values = [score, 4 - score]

plt.figure(figsize=(5, 5))
plt.pie(values, labels=labels, autopct='%1.1f%%')
plt.title("Password Strength Analysis")
plt.show()# Password-strength-checker