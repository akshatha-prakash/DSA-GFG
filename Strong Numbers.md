## 01. Strong Numbers

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/strong-numbers4336/1)

### Problem Description

**Task:** A Strong Number is a number whose value is equal to the sum of the factorials of its digits.Given a positive integer n, find if it is a Strong Number.Examples:Input: 145

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** The sum of the factorials of its digits is: 1! + 4! + 5! = 1 + 24 + 120 = 145. Since the sum equals the original number, 145 is a Strong Number.

##### Example 2

- **Input:**
```text
5314
```
- **Output:**
```text
false
```
- **Explanation:** The sum of the factorials of its digits is not equal to 5314. Therefore, it is not a Strong Number.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-11-30 19:33:24
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def isStrong(self, n):
        # code here
        original=n
        total=0
        while n>0:
            digit=n%10
            
            fact=1
            for i in range(1,digit+1):
                fact = fact*i
            total+=fact
            n=n//10
        return original==total
```

*Generated on: 12/12/2026, 4:01:28 PM*