## 01. Sieve of Eratosthenes

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sieve-of-eratosthenes5242/1)

### Problem Description

**Task:** My SubmissionsRefresh Time (IST)StatusMarksLangTest CasesCode2026-12-01 21:46:48Correct4python31115 / 1115View

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** Not found
- **Expected Auxiliary Space Complexity:** Not found

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-01 21:46:48
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def sieve(self, n):
        # code here 
        is_prime = [True]*(n+1)
        is_prime[0] = False
        is_prime[1] = False
        
        p=2
        while p*p<=n:
            if is_prime[p]:
                for i in range(p*p,n+1,p):
                    is_prime[i]=False
            p+=1
        primes=[]
        for i in range(2,n+1):
            if is_prime[i]:
                primes.append(i)
        return primes
```

*Generated on: 12/18/2026, 7:31:42 PM*