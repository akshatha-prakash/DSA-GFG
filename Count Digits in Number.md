## 01. Count Digits in Number

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/count-total-digits-in-a-number/1)

### Problem Description

**Task:** Given a number n, return the count of digits in this number.Examples :Input: n = 1567

#### Examples

##### Example 1

- **Output:**
```text
5
```
- **Explanation:** The number of digits in 99999 is 5.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-12-12 14:54:53
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def countDigits(self, n: int) -> int:
        # Code here\
        if n==0:
            return 1
        n=abs(n)    
        count=0
        while n>0:
            count+=1
            n=n//10
        return count
```

#### Solution 2 (Python)

- **Submitted:** 2026-11-10 13:23:55
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def countDigits(self, n: int) -> int:
        # Code here
        if n == 0:
            return 1
        n = abs(n)
        count = 0
        while n>0:
            count+=1
            n = n//10
        return count
```

*Generated on: 12/12/2026, 3:34:32 PM*