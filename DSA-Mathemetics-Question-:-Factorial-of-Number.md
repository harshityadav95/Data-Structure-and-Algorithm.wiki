### Factorial of Number

Given a positive integer N. The task is to find factorial of N

Input:
N = 4
Output: 24
Explanation: 4! = 4 * 3 * 2 * 1 = 24

Input:
N = 13
Output: 6227020800
Explanation: 
13! = 13 * 12 * .. * 1 = 6227020800

You don't need to read input or print anything. Your task is to complete the function factorial() that takes N as parameter and returns factorial of N.

- Expected Time Complexity : O(N)
- Expected Auxilliary Space : O(1)

# Code : take care of the value of the return type

`long long factorial(int N) {`

    `long long f=1;`

    `for (int i=1;i<=N;i++)`

    `f*=i;`

`return f;`




