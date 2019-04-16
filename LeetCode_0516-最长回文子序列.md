
给定一个字符串s，找到其中最长的回文子序列。可以假设s的最大长度为1000。

示例 1:
输入:

"bbbab"

输出:

4

一个可能的最长回文子序列为 "bbbb"。

示例 2:
输入:

"cbbd"

输出:

2

一个可能的最长回文子序列为 "bb"。

## 解答
#### 方法一
状态转移方程为(i为左起结点）
> if(s[i] = s[j]
>  dp[i][j] = dp[i-1][j+1] + 2;  
> if(s[i] != s[j])
>  dp[i][j] = max(dp[i+1][j],dp[i][j+1])

```
class Solution {
public:
    int longestPalindromeSubseq(string s) {
        int len = s.size();
        vector<vector<int>> dp(len,vector<int>(len,0));
        //每个数都是它自己的回文
        for(int i=len-1;i>=0;i--){
            dp[i][i]=1;
            for(int j=i+1;j<len;j++) {
                if(s[i]==s[j]) {
                    dp[i][j]=dp[i+1][j-1]+2;
                } else {
                    dp[i][j]=max(dp[i+1][j],dp[i][j-1]);
                }
            }
        }
        return dp[0][len-1];
    }
};
```