# Project-Euler-Documentations
A repository containing my project euler solutions and the documentations behind them demonstrating my thought processes , problem solving , how I respond to setbacks and how I came up with optimisations and fixes to obtain clean efficient solutions to problems.


| Problem ID | Problem Title | Difficulty Rank | Primary Topics | Key Technique / Takeaway | Write-up |
| ---------- | ------------- | --------------- | -------------- | ------------------------ | -------- |
| 001 | Multiples Of 3 Or 5|Rank 7 |Basic loops, modulo arithmetic, and inclusion–exclusion principle|No major takeaway made , but did lead to a usage of inclusion-exclusion to obtain required values, which I had not used often before , allowing me to develop in using it||  
| 002 |Even Fibonnaci Numbers|Rank 3|Fibonacci sequence generation and parity filtering|Utilised loops to generate a fibonacci sequence , then used parity to obtain the required terms || 
| 003 |Largest Prime Factor|Rank 8 |Prime factorization and trial division|Learnt trial division to obtain largest prime factors,Used prime factorization to obtain prime factors by using trial division from 1 to $\sqrt{x}$ on factors to divide by prime factors until reaching the last and largest prime factor||
| 004 |Largest Palindrome Product|Rank 13 |Nested for loops , String Manipulation |No key takeaway made , used string slicing to reverse the string of a product and see if palindromic | |
| 005 |Smallest Multiple|Rank 11 |Least Common Multiple (LCM) and prime power decomposition|Realised lcm of 1 to 20 = lcm of 11 to 20 , used lcm of numbers 11 to 20 as this equals the lcm of numbers 1 to 20 ||
| 006 |Sum Square Difference|Rank 1|Sum of  arithmetic series and sum of squares of natural numbers|No key takeaways made ,used standard sum formulas to obtain the results for sum|| 
| 007 |10001st Prime |Rank 6|Primality testing and prime number generation|Found out how to test primality of a number by searching between 2 and root n for any factors of the number and if there are none then the number is prime , used primality checking via searching for factors of a number from 2 to root n and then checked for primes until our required 10001st prime had been found|| 
| 008 |Largest Product In A Series|Rank 27|Sliding window technique and string-to-integer parsing|Helped me to improve on my string to integer parsing skills , used string to integer parsing and the sliding window technique (although using the sliding window technique without knowing what it was)|| 
| 009 |Special Pythagorean Triplet|Rank 5|Pythagorean / Euclidean geometry , Algebra|No key takeaways made , used pythagoras' theorem and for loops to search for and try values of a ,b, and c until they meet the conditions|| 
| 010 |Summutation Of Primes|Rank 14|Prime number generation within bounds|No key takeaways made , used prime number generation to find all the primes below 2 million and add these together|| 
| 011 |Largest Product In A Grid |Rank 52 |2D arrays and array traversal| Improved 2D array skills and learnt to properly traverse 2D arrays in all directions , traversed the array in all directions and multiplied each set of 4 adjacent numbers in the same direction to obtain products , then compared to the largest product each time to find largest product||
| 012 |Highly Divisible Triangular Number |Rank 37 |Divisor count checking , triangular number generation|No key takeaways made but utilise divisor count checking and triangular number generation for the first time , used divisor count check and triangular number generation functions || 
| 013 |Large Sum |Rank 39|String to integer parsing , Arbitrary-precision arithmetic|Learnt arbitrary-precision arithmetic to bypass number bit limits, Used string to integer parsing to convert 50 digit sections of the number into 50 digit strings then convert these into integers and add together || 
| 014 |Longest Collatz Sequence |Rank 34|Recursion , Memoization / caching|Learnt how to apply recursion via solving this problem , used recurrence relation sequences that continue until reaching 0 and obtained their length||
| 015 |Lattice Paths|Rank 61| | | | 
| 016 |Power Digit Sum|Rank 4|Exponentiation , String to Integer parsing |Learnt how to bypass integer bit limits in python , used exponentiation and string to integer parsing ||
| 017 |Number Letter Counts|Rank 73|String manipulation, rule-based parsing, and edge-case logic|Learnt rule basing parsing using selection to store the digits in word form , used rule based parsing to convert digits into word form , then used concatenation to add all these words to a string , then check the length of the string to get the amount of letters used in it || 
| 018 |Maximum Path Sum I| Rank 67|2D arrays and array traversal , Dynamic Programming|Struggling on how to do this problem without brute force I learnt the necessary algorithm to efficiently solve it without brute force (bottom up dynamic programming) , I used bottom up dynamic programming to efficiently find the maximum path without brute force||
| 019 |Counting Sundays|Rank 70| | | |
| 020 |Factorial Digit Sum|Rank 4|Arbitrary-precision arithmetic ,integer to string parsing|No key takeaways made ,bypassed bit limits and used integer to string conversion to find sum of digits| |
| 021 |Amicable numbers|Rank 48| | | |
| 022 |Names Scores|Rank 17| | | |
| 023 |Non-Abundant Sums|Rank 80| | | |
| 024 |Lexicographic Permutations|Rank 64| | | |
| 025 |1000 Digit Fibonacci Number|Rank 43| | | |
