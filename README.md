"""
HACKERRANK BASIC PRACTICE QUESTIONS
-----------------------------------
"""

# =====================================================
# 1️⃣ PRINT SQUARES
# =====================================================
# Question:
# Given an integer n, print the square of all non-negative
# integers less than n.

# Example Input:
# 5
# Output:
# 0
# 1
# 4
# 9
# 16

if __name__ == '__main__':
    n = int(input("Enter number for square problem: "))
    
    print("\nSquares:")
    for i in range(n):
        print(i * i)


# =====================================================
# 2️⃣ PRINT NUMBERS FROM 1 TO N (WITHOUT SPACES)
# =====================================================
# Question:
# Print numbers from 1 to n as a continuous string.

# Example Input:
# 3
# Output:
# 123

    n2 = int(input("\nEnter number for print problem: "))
    
    print("Numbers without spaces:")
    for i in range(1, n2 + 1):
        print(i, end="")
    
    print()  # for new line


# =====================================================
# 3️⃣ LEAP YEAR
# =====================================================
# Question:
# Return True if the year is leap year, otherwise False.

# Example Input:
# 2000
# Output:
# True

    year = int(input("\nEnter year to check leap year: "))
    
    def is_leap(year):
        return (year % 4 == 0 and year % 100 != 0) or (year % 400 == 0)
    
    print("Is Leap Year:", is_leap(year))