## 01. Prime Number

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/prime-number2314/1)

### Problem Description

**Task:** My SubmissionsRefresh Time (IST)StatusMarksLangTest CasesCode2026-11-30 19:55:09Correct0python31125 / 1125View2026-11-30 19:53:15Correct2python31125 / 1125View

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** Not found
- **Expected Auxiliary Space Complexity:** Not found

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-11-30 19:55:09
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def isPrime(self, n):
        # code here
        if n<=1:
            return False
            # n**0.5 =calculates the sqrt of n
        for i in range(2,int(n**0.5)+1):
            if n%i==0:
                return False
        return True
```

#### Solution 2 (Python)

- **Submitted:** 2026-11-30 19:53:15
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def isPrime(self, n):
        # code here
        if n<=1:
            return False
        for i in range(2,int(n**0.5)+1):
            if n%i==0:
                return False
        return True
```

*Generated on: 12/18/2026, 7:30:35 PM*