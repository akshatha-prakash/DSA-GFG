## 01. Armstrong Numbers

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/armstrong-numbers2727/1)

### Problem Description

**Task:** My SubmissionsRefresh Time (IST)StatusMarksLangTest CasesCode2026-11-30 18:47:36Correct2python3115 / 115View

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** Not found
- **Expected Auxiliary Space Complexity:** Not found

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-11-30 18:47:36
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def armstrongNumber(self, n: int) -> bool:
        # code here
        original=n
        count=len(str(n))
        total=0
        while n>0:
            digit=n%10
            total+=digit**count
            n=n//10
        return original==total
```

*Generated on: 12/18/2026, 7:28:52 PM*