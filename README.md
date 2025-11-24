# mobius-function-implementation
This project explores the Möbius Function μ(n), a fundamental arithmetic function in number theory, widely used in combinatorics, multiplicative functions, and the Möbius Inversion Formula.

PROGRAM.PY

    def mobius(n):
     if n == 1:
         return 1

    count = 0
    i = 2

    while i * i <= n:
        if n % i == 0:
            # if i divides n again, then n is not square-free
            n = n // i
            if n % i == 0:
                return 0
            count += 1
        else:
            i += 1

    # if anything remains, it's a prime factor
    if n > 1:
        count += 1

    # if number of prime factors is odd, return -1 else 1
    if count % 2 == 1:
        return -1
    else:
        return 1
        
    # User section
        num = int(input("Enter n: "))
        print("μ(", num, ") =", mobius(num))
