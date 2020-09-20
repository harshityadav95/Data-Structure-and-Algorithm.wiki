### Addition Under Modulo

You are given two numbers a and b. You need to find the sum of a and b under modulo M (M = 109+7)

Input:
a = 9223372036854775807
b = 9223372036854775807
Output: 582344006
Explanation: 9223372036854775807 +
9223372036854775807 = 
18446744073709551614.
Now do (18446744073709551614) mod (109+7)
= 582344006

You don't need to read input or print anything. Your task is to complete the function sumUnderModulo() that takes a and b as parameters and returns sum of a and b under modulo M.

Expected Time Complexity : O(1)
Expected Auxilliary Space :  O(1)

Code 👍

    int M=1000000007;
    return ((a%M)+(b%M))%M;