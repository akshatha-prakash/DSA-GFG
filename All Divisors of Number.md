## 01. All Divisors of Number

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/all-divisors-of-a-number/1)

### Problem Description

**Task:** My SubmissionsRefresh Time (IST)StatusMarksLangTest CasesCode2026-12-12 15:50:42Correct0python31120 / 1120View2026-11-11 12:45:09Correct2python31120 / 1120ViewDiscussions ( 137 Threads )Most Recent Commenting as Akshatha PComment AnonymouslySubmit💡Discussion Guidelines×Please avoid posting complete solutions or full code in the comments.Ask questions, share hints, discuss approaches, or report any issues. Let's help everyone learn together.Sylvester3 months agoSep 09, 2026 17:16 (GMT +5:30)class Solution: def getDivisors(self, n): # code here answers = [] limit = int(n ** 0.5)
for i in range(1, limit + 1): if n % i = = 0: answers.append(i)
if i ! = n // i: answers.append(n // i)
answers.sort()
return answers0ReplySylvester3 months agoSep 09, 2026 17:09 (GMT +5:30)class Solution {
getDivisors(n) {
// code here
let answers = [];
let limit = Math.sqrt(n);
for (let i = 1; i <= limit; i++) {
if (n % i = = 0) {
answers.push(i);
if (i ! = = n / i) {
answers.push(n / i);
}
}
}
return answers.sort((a, b) = > a - b);
}
}
0Replyuser_ixmiun1dsen3 months agoSep 07, 2026 10:43 (GMT +5:30)With help and inspiration from:
- Ansh Gulati- Abha kumari#define ll long long#define i64 int64_t
class Solution { public: vector < int > getDivisors(int n) { // code here vector < int > ans; for(i64 i = 1; i*i <= n; i++) { if (n%i = = 0) { ans.push_back(i); if ((n/i) ! = i) { ans.push_back(n/i); } } } sort(ans.begin(),ans.end()); return ans; }};0ReplyAnonymous_Geek3 months agoSep 01, 2026 17:12 (GMT +5:30)class Solution {
public:
vector < int > getDivisors(int n) {
// code here
vector < int > ans;
int i;
for(i = 1; i*i <= n; i++)
{
if(n%i = = 0)
{
ans.push_back(i);
}
}
--i;
for(; i >= 1; i--)
{
if(n%i = = 0 && i! = n/i)
{
ans.push_back(n/i);
}
}
return ans;
}
};
0ReplyKanchi Guru Goutham4 months agoAug 11, 2026 00:08 (GMT +5:30)import mathclass Solution: def getDivisors(self, n): # code here listed = [] for i in range(1,round(math.sqrt(n))+1): if n%i = = 0: listed.append(i) if n//i ! = i: listed.append(n//i) listed.sort() return listed1Replymohit4 months agoJul 18, 2026 18:54 (GMT +5:30)class Solution {
public ArrayList < Integer > getDivisors(int n) {
// code here
ArrayList < Integer > res = new ArrayList < > ();
for (int i = 1; i*i <= n; i++) {
if (n % i = = 0) {
res.add(i);
if ((n / i) ! = i) {
res.add(n/i);
}
}
}
Collections.sort(res);
return res;
}
}
1ReplyAbha kumari5 months agoJun 29, 2026 13:05 (GMT +5:30)class Solution { public: vector < int > getDivisors(int n) { // vector < int > v; set < int > st; // code here for(int i = 1;i <= sqrt(n);i++){ if(n%i = = 0){ st.insert(i); if((n/i)! = 1){ st.insert(n/i); } } } vector < int > v(st.begin(),st.end()); return v; }};0Reply(Show 1 Replies)Archi Lodha6 months agoJun 02, 2026 09:26 (GMT +5:30)class Solution {public: vector < int > getDivisors(int n) { vector < int > ans;
for(int i = 1; i <= n; i++) { if(n % i = = 0) { ans.push_back(i); } }
return ans; }};0ReplyRohit yadav7 months agoMay 13, 2026 13:44 (GMT +5:30)js0ReplyGANESH KUMAR GANI8 months agoMar 31, 2026 20:50 (GMT +5:30)// C++ Solution class Solution { public: void print_divisors(int n) { vector < int > large; for(int i = 1; i * i <= n; i++) { if(n % i = = 0) { cout < < i < < " "; if(i ! = n / i) { large.push_back(n / i); } } } // print large divisors in reverse for(int i = large.size() - 1; i >= 0; i--) { cout < < large[i] < < " "; } }};0Reply

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** Not found
- **Expected Auxiliary Space Complexity:** Not found

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-12-12 15:50:42
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def getDivisors(self, n):
        # code here
        divisors=[]
        for i in range(1,int(n**0.5)+1):
            if n%i==0:
                divisors.append(i)
                if i!=n//i:
                   divisors.append(n//i)
        return sorted(divisors)
```

#### Solution 2 (Python)

- **Submitted:** 2026-11-11 12:45:09
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def getDivisors(self, n):
        # code here
        divisors = []
        for i in range(1,int(n**0.5) + 1):
            if n%i==0:
                divisors.append(i)
                if i!= n // i:
                    divisors.append(n//i)
        return sorted(divisors)
```

*Generated on: 12/12/2026, 3:52:57 PM*