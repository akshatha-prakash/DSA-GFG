## 01. Factorial

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/factorial5739/1)

### Problem Description

**Task:** My SubmissionsRefresh Time (IST)StatusMarksLangTest CasesCode2026-12-01 21:58:47Correct1python31130 / 1130View

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** Not found
- **Expected Auxiliary Space Complexity:** Not found

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-01 21:58:47
- **Status:** Correct
- **Marks:** 1

```python
class Solution:
    def factorial(self, n: int) -> int:
        # code here
        fact=1
        for i in range(1,n+1):
            fact=fact*i
        return fact
```

*Generated on: 12/18/2026, 7:32:36 PM*