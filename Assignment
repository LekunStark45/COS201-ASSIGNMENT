def calculate_tax(status, income):
    # Tax brackets for each filing status
    brackets = [
        [8350, 33950, 82250, 171550, 372950],  # Single
        [16700, 67900, 137050, 208850, 372950],  # Married Joint
        [8350, 33950, 68525, 104425, 186475],  # Married Separate
        [11950, 45500, 117450, 190200, 372950]  # Head of Household
    ]

    rates = [0.10, 0.15, 0.25, 0.28, 0.33, 0.35]
    limits = brackets[status]
    tax = 0
    prev = 0

    for i in range(len(limits)):
        if income > limits[i]:
            tax += (limits[i] - prev) * rates[i]
            prev = limits[i]
        else:
            tax += (income - prev) * rates[i]
            return tax

    tax += (income - prev) * rates[-1]
    return tax

print("Filing Status:")
print("0 - Single")
print("1 - Married Filing Jointly or Qualifying Widow(er)")
print("2 - Married Filing Separately")
print("3 - Head of Household")

try:
    status = int(input("Enter filing status (0-3): "))
    income = float(input("Enter taxable income: $"))

    if status not in [0, 1, 2, 3] or income < 0:
        print("Invalid input.")
    else:
        result = calculate_tax(status, income)
        print(f"Tax owed: ${result:.2f}")

except:
    print("Something went wrong. Try again.")
