# assignment-1
'''
Name: Rohit Kumar Sahu 
Enrollment:0157CS231164
Batch:06
Batch Time: 12:10-1:40 
'''
#Conditional Statement
#Q1- Write a program to check whether a number is positive,negative,or zero.
# num = int(input("Enter a Number:- \n"))
# if num > 0:
#     print(f"{num} is a positive number")
# elif num == 0:
#     print(f"{num} is a Zero ")
# else:
#     print(f"{num} is a negative number")

# Q2- Write a program to check whether a number is even or odd.    
# num = int(input("Enter a Number:- "))
# if num % 2 == 0:
#     print(f"{num} is an Even Number.")
# else:
#     print(f"{num} is an Odd Number.")

# Q3- Write a program to check if a given year is a leap year or not.
# num = int(input("Enter a Number:- \n"))
# if num % 4 == 0 and num % 100 != 0 or num % 400 == 0:
#     print(f"{num} is a Leap Year.")
# else:
#     print(f"{num} is not a Leap Year.")

# Q4- Write a program to find the greatest of two numbers.
# num1 = int(input("Enter the 1st Number:-"))
# num2 = int(input("Enter the 2nd Number:-"))
# if num1 > num2:
#     print(f"{num1} is greater the {num2}.")
# else:
#     print(f"{num2} is greater then {num1}")

# Q5- Write a program to check whether a person is eligible to vote (age >=18).
# age = int(input("Enter your Age:- "))
# if age >= 18:
#     print(f"You are eligible to Vote.")
# else:
#     print(f"Not Eligible to Vote.)")

# Q6- Write a program to check whether a given character is a vowel or consonant.
# word = input("Enter One Alphabet = ") 
# word = word.lower()
# li = ['a','e','i','o','u']
# if word in li:
#     print(f"{word} is a VOWEL")
# else:
#     print(f"{word} is a CONSONENT")

# Q7- Write a program to check if a number is divisible by 5.
# num = int(input("Enter Any Number:- "))
# if num % 5 == 0:
#     print(f" {num} is Divisible by 5.")
# else:
#     print(f"{num} is not Divisible by 5")

# Q8- Write a program to determine whether a given number is a single-digit,two-digit,or more than two-digitnumber.
# num = int(input("Enter Any Number:- "))
# if -10 < num < 10:
#     print(f"{num} is Single plDigit Number.")
# elif -100 < num < 100:
#     print(f"{num} is Two Digit Number.")
# else:
#     print(f"{num} is more then 2 digit number.")

# Q9- Write a program to check whether a student has passed or failed (passing marks =40).
# num = int(input("Enter your Marks:-"))
# if num > 39:
#     print(f"Student is PASS.")
# else:
#     print(" You are fail ")

# Q10- Write a program to find whether the entered number is a multiple of both 3 and 7.
# num = int(input("Enter a Number: "))
# if num % 21 == 0:
#     print(f"{num} is a multiple of both 3 and 7.")
# else:
#     print(f"{num} is not a multiple of both 3 and 7.")

# Ladder if & Nested if

# Q1- Write a program to find the greatest among three numbers.
# num1 = int(input("Enter the 1st Number: "))
# num2 = int(input("Enter the 2nd Number: "))
# num3 = int(input("Enter the 3rd Number: "))
# if num1 > num2 and num1 > num3:
#     print(f"{num1} is greatest ")
# elif num2 > num3:
#     print(f"{num2} is greatest ")
# else:
#     print(f"{num3} is greatest")

# Q2- Write a program to classify a person based on age:Child (<13),Teenager (13-19),Adult (20-59),Senior (60+).
# age = int(input("Enter your age: "))
# if 0 < age < 13:
#     print(f"You are a Child of age = {age}.")
# elif 13 < age < 20:
#     print(f"You are a Teenage of age = {age}.")
# elif 19 < age < 60:
#     print(f"You are an Adult of age = {age}.")
# elif age > 59:
#     print(f"You are a Senior Citizen of age = {age}.")
# else:
#     print(f"You are not even BORN yet.")

# Q3- Write a program to assign grades based on marks: 90-100:A,75-89:B,50-74:C,35-49:D,<35:Fail.
# marks = int(input("Enter your Marks: "))
# if 89 < marks < 101:
#     print("Grade 'A'")
# elif 74 < marks < 90:
#     print(" Grade 'B'.")
# elif 49 < marks < 75:
#     print("Grade 'C'")
# elif 34 < marks < 50:
#     print("Grade 'D'")
# elif 35 > marks > -1:
#     print(" 'FAIL'")
# else:
#     print("Please Enter valid marks!")

# Q4- Write a program to check the type of triangle(equilateral,isosceles,or scalene)based on sides.
# num1 = int(input("Enter the Length of 1st Side: "))
# num2 = int(input("Enter the Length of 2nd Side: "))
# num3 = int(input("Enter the Length of 3rd Side: "))
# if num1 == num2 and num2 == num3:
#     print("given Traingle is an Equilateral Traingle.")
# elif num1 == num2 or num2 == num3 or num1 == num3:
#     print("given Traingle is an Isosceles Traingle.")
# else:
#     print("given Traingle is a Scalene Traingle.")

# Q5- Write a program to check if a character is uppercase,lowercase,digit,or special symbol.
# ch = input("Enter a character: ")
# if ch.isupper():
#     print(f"{ch} is an uppercase letter")
# elif ch.islower():
#     print(f"{ch} is a lowercase letter")
# elif ch.isdigit():
#     print(f"{ch} is a digit.")
# else:
#     print(f"{ch} is a special symbol.")

# Q6- Write a program to calculate electricity bill based on units:Up to 100 units:5 per unit,101-200 units:7 per unit,Above 200 units:10 per unit.
# u = int(input("Enter Your unit: "))
# if 0 <= u <= 100:
#     print(f"Your bill = {u*5}")
# elif 200 >= u > 100:
#     print(f"Your bill = {(u-100)*7+500}")
# elif u > 200:
#     print(f"Your bill = {(u-200)*10+1200}")
# else:
#     print("Invalid Input!")

# Q7- Write a program to determine the largest of four numbers using nested if.
# num1 = int(input("Enter the 1st Number: "))
# num2 = int(input("Enter the 2nd Number: "))
# num3 = int(input("Enter the 3rd Number: "))
# num4 = int(input("Enter the 4th Number: "))
# if num1 > num2 :
#     if num1 > num3:
#         if num1 > num4:
#             print(f"{num1} is greatest")
# elif num2 > num3:
#     if num2 > num4:
#         print(f"{num2} is greatest")
# elif num3 > num4:
#     print(f"{num3} is greatest")
# else:
#     print(f"{num4} is greatest")

# Q8- Write a program to check if a given year is a century year and also a leap year.
# y = int(input("Enter your Year: "))
# if y % 100 == 0 and y % 400 == 0:
#     print(f"The given year = {y} is a century and also a leap year.")
# elif y % 100 == 0 and y % 400 != 0:
#     print(f"The given year = {y} is a century but not a leap year.")
# elif y % 4 == 0 and y % 100 != 0 or y % 400 == 0:
#     print(f"The given year = {y} is not a century but a leap year.")
# else:
#     print(f"The given year = {y} is neither a century not a leap year.")

# Q9- Write a program to classify BMl value:Underweight (<18.5),Normal (18.5-24.9),Overweight (25-29.9),Obese (30+).
# w = float(input("Enter your Weight in Kilograms: "))
# h = float(input("Enter your Height in Meters: "))
# b = w//(h*h)
# print(f"Your BMI = {b}")
# if b < 18.5:
#     print(f"Underweight")
# elif 18.4 < b < 25:
#     print(f"Normal")
# elif 24.9 < b < 30:
#     print(f"Overweight")
# else:
#     print(f"Obese")

# Q10- Write a program to display the smallest number among three using nested if.
# num1 = int(input("Enter the 1st Number: "))
# num2 = int(input("Enter the 2nd Number: "))
# num3 = int(input("Enter the 3rd Number: "))
# if num1 < num2 :
#     if num1 < num3:
#         print(f"{num1} is smallest among these three numbers.")
# elif num2 < num3:
#     print(f"{num2} is smallest among these three numbers.")
# else:
#     print(f"{num3} is greatest among.")

# For Loop Problems:-

# Q1- Write a program using a for loop to print all Armstrong numbers between 100 and 999. (Armstrong number:sum of cubes of digits equals the number itself. Example: 153 => 1³+5³+3³ = 153).
# for num in range(100, 1000):
#     hundreds = num // 100
#     tens = (num // 10) % 10
#     units = num % 10
#     cube_sum = hundreds**3 + tens**3 + units**3
#     if cube_sum == num:
#         print(num)

# Q2- Write a program to generate and display the first n prime numbers using a for loop. 
# n = int(input("Enter how many prime numbers you want: "))
# num = 2   
# primes_found = 0
# for num in range(2, 1000):  
#     is_prime = True
#     for i in range(2, num):
#         if num % i == 0:
#             is_prime = False
#             break
#     if is_prime:
#         print(num)
#         primes_found += 1
#         if primes_found == n:   
#             break
                                                             
# Q3- Write a program to display all numbers from 1 to 500 that are divisible by 3, but the sum of their digits should not exceed 10. 
# for num in range(1, 501):
#     if num % 3 == 0:
#         digit_sum = sum(int(d) for d in str(num))  
#         if digit_sum <= 10:
#             print(num)

# Q4- Write a program using a for loop to print a pyramid of stars (*) of height n. Example for n=4: 
# '''
# * 
# *** 
# ***** 
# ******* 
# '''
# n = int(input("Enter height of pyramid: "))
# for i in range(n):
#     stars = 2 * i + 1  
    # print("*" * stars)

# Q5- Write a program to accept a string and check whether it is a pangram (contains all 26 alphabets at least once) using a for loop. 

# string = input("Enter a string: ").lower()
# alphabets = "abcdefghijklmnopqrstuvwxyz"
# is_pangram = True
# for ch in alphabets:
#     if ch not in string:
#         is_pangram = False
#         break
# if is_pangram:
#     print("The string is a pangram.")
# else:
#     print("The string is NOT a pangram.")

# Q6- Write a program using a for loop to print all twin primes between 1 and 100. (Twin primes: pairs of prime numbers with a difference of 2, e.g., (3,5), (11,13)). 
# print("Twin primes between 1 and 100 are:")
# for n in range(2, 99):
#     for i in range(2, n):
#         if n % i == 0:
#             break
#     else:
#         for j in range(2, n+2):
#             if (n+2) % j == 0:
#                 break
#         else:
#             print(f"({n}, {n+2})")

    
# Q7- Write a program that accepts a number from the user and prints whether it is a Harshad number (number divisible by the sum of its digits) using a for loop. 
# num = int(input("Enter a number: "))
# sum_digits = 0
# for d in str(num):  
#     sum_digits += int(d)
# if num % sum_digits == 0:
#     print(num, "is a Harshad number")
# else:
#     print(num, "is not a Harshad number")
    
# Q8- Write a program to generate Pascal’s Triangle up to n rows using a for loop. 
# n = int(input("Enter number of rows: "))
# for i in range(n):
#     print(" " * (n - i), end="")
#     num = 1
#     for j in range(i + 1):
#         print(num, end=" ")
#         num = num * (i - j) // (j + 1)
#     print()
                                                         
# Q9- Write a program using a for loop to display the sum of the series: 1² + 2² + 3² + ... + n² 
# n = int(input("Enter the value of n: "))
# sum = 0
# for i in range(1, n + 1):
#     sum += pow(i, 2)
# print(f"Sum of squares = {sum}")
         
# Q10- Write a program that accepts a number from the user and prints whether it is a Strong number (sum of factorials of digits = number itself) using a for loop. Example: 145 => 1! + 4! + 5! = 145. 
# num = int(input("Enter a number: "))
# temp = num
# sum_fact = 0
# while temp > 0:
#     digit = temp % 10
#     fact = 1
#     for i in range(1, digit + 1):
#         fact *= i
#     sum_fact += fact
#     temp //= 10
# if sum_fact == num:
#     print(num, "is a Strong number")
# else:
#     print(num, "is not a Strong number")

# While Loop Problems:-

# Q11- Write a program using a while loop to find the reverse of a number and check if the reversed number is prime. Example: Input = 73 → Reverse = 37 → Prime. 
# n = int(input("Enter a number under 100: "))
# rev = 0
# temp = n
# while temp > 0:
#     digit = temp % 10
#     rev = rev * 10 + digit
#     temp //= 10
# print(f"Reversed number:{rev}")
# if rev > 1:
#     for i in range(2, rev):
#         if rev % i == 0:
#             print(f"{rev} is not a prime number")
#             break
#     else:
#         print(f"{rev} is a prime number")
# else:
#     print(f"{rev} is not a prime number")

# Q12- Write a program that continues to accept numbers from the user until the sum of digits of all numbers entered becomes greater than 100. 
# total_sum = 0
# while total_sum <= 100:
#     n = int(input("Enter a number: "))
#     digit_sum = 0
#     temp = n
#     while temp > 0:
#         digit_sum += temp % 10
#         temp //= 10
#     total_sum += digit_sum
#     print(f"Sum of digits of {n} = {digit_sum}")
#     print(f"Total sum so far = {total_sum}")
# print("Stopped because total sum of digits exceeded 100.")

# Q13- Write a program using a while loop to check whether a number is a Duck number (a number containing zero but not starting with zero, e.g., 202, 1203). 
# num = input("Enter a number: ")
# if num[0] == '0':
#     print(f"{num} is NOT a Duck number.")
# else:
#     i = 0
#     found_zero = False
#     while i < len(num):
#         if num[i] == '0':
#             found_zero = True
#             break
#         i += 1
#     if found_zero:
#         print(f"{num} is a Duck number.")
#     else:
#         print(f"{num} is NOT a Duck number.")

# Q14- Write a program using a while loop to accept a number and check if it is a Happy number. (A number is happy if repeatedly replacing it with the sum of squares of its digits eventually reaches 1). Example: 19 is a happy number. 
# n = int(input("Enter a number: "))
# seen = set()
# while n != 1 and n not in seen:
#     seen.add(n)
#     s = 0
#     while n > 0:
#         d = n % 10
#         s += d * d
#         n //= 10
#     n = s
# if n == 1:
#     print("Happy number")
# else:
#     print("Not a happy number")

                                                                                              
# Q15- Write a program using a while loop to find the largest prime factor of a given number. 
# n = int(input("Enter a number: "))
# i = 2
# largest = 1
# while i <= n:
#     if n % i == 0:
#         largest = i
#         n //= i
#     else:
#         i += 1
# print(f"Largest prime factor: {largest}")
                                                                                              
# Q16- Write a program to repeatedly accept a string from the user until the string entered is a palindrome.
# while True:
#     s = input("Enter a string: ")
#     if s == s[::-1]:
#         print(f"Palindrome entered: {s}")
#         break
#     else:
#         print("Not a palindrome, try again.")

                                                                                              
# Q17- Write a program using a while loop to compute the sum of digits of a number until the result becomes a single-digit number (Digital root). Example: 9875 => 9+8+7+5=29 => 2+9=11 => 1+1=2. 
# num = int(input("Enter a number: "))
# while num > 9:
#     sum_digits = 0
#     temp = num
#     while temp > 0:
#         sum_digits += temp % 10
#         temp //= 10
#     num = sum_digits
# print(f"Digital root is: {num}")
                                                                                              
# Q18- Write a program using a while loop to generate the Collatz sequence for a given number. (Rule: If n is even => n/2, if odd => 3n+1. Continue until n=1). 
# n = int(input("Enter a number: "))
# while n != 1:
#     print(n, end=" ")
#     if n % 2 == 0:
#         n //= 2
#     else:
#         n = 3 * n + 1
# print(1)
    
# Q19- Write a program using a while loop to accept a number and check whether it is a Kaprekar number. (Kaprekar number: if square of the number can be split into two parts whose sum equals the number. Example: 45²=2025 => 20+25=45). 
# n = int(input("Enter a number: "))
# sq = str(n * n)
# d = len(str(n))
# left = sq[:-d] or "0"
# right = sq[-d:]
# if int(left) + int(right) == n:
#     print("Kaprekar number")
# else:
#     print("Not a Kaprekar number")
    
# Q20- Write a program to simulate an ATM machine using a while loop where a user can: • Check balance • Deposit money • Withdraw money (only if balance is sufficient) • Exit Continue until the user chooses to exit.   
# balance = 0
# while True:
#     print("\n1. Check Balance\n2. Deposit\n3. Withdraw\n4. Exit")
#     choice = int(input("Enter choice: "))
#     if choice == 1:
#         print(f"Balance: {balance}")
#     elif choice == 2:
#         amt = int(input("Enter amount: "))
#         balance += amt
#     elif choice == 3:
#         amt = int(input("Enter amount: "))
#         if amt <= balance:
#             balance -= amt
#         else:
#             print("Insufficient balance")
#     elif choice == 4:
#         print("Thanks for Choosing our service :)")
#         break
#     else:
#         print("Invalid")
