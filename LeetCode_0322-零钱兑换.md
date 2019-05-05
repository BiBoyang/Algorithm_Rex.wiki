
给定不同面额的硬币 coins 和一个总金额 amount。编写一个函数来计算可以凑成总金额所需的最少的硬币个数。如果没有任何一种硬币组合能组成总金额，返回 -1。

示例 1:

输入: coins = [1, 2, 5], amount = 11
输出: 3 
解释: 11 = 5 + 5 + 1

示例 2:

输入: coins = [2], amount = 3
输出: -1

说明:
你可以认为每种硬币的数量是无限的。

## 解答
#### 方法一
动态规划解决。
经典的背包问题。
```
class Solution {
public:
    int coinChange(vector<int>& coins, int amount) {
        //dp[i]表示钱数为i时需要的最少的硬币数
        /* 转移方程
        * dp[i] = min(dp[i], dp[i - coins[j]] + 1)
        */
        vector<int> dp(amount + 1,-1);
        dp[0] = 0;
        for (int i = 1; i <= amount; ++i) {
            int minCost = -1;
            for (auto coin : coins) {
                //遍历硬币
                //如果当前i-coin大于0，表示当前存在空间
                if (i-coin >= 0 && dp[i-coin] >= 0) {
                    if (minCost == -1 || dp[i-coin] < minCost) {
                        minCost = dp[i-coin];
                    }
                }
            }
            if (minCost != -1) {
                dp[i] = 1 + minCost;
            }
        }
        return dp[amount];      
    }
};
```

#### 方法二
bfs法。
```
class Solution {
private:
    int minsum;  
public:
    int coinChange(vector<int>& coins, int amount) {
        if(coins.empty())
            return -1;
        sort(coins.begin(),coins.end());
        if(amount == 0) return 0;
        if(amount < coins[0])
            return -1;
        minsum=INT_MAX;
        int sum=0;
        dfs(coins,amount,sum,coins.size() - 1);
        if(minsum == INT_MAX) return -1;
        return minsum;
    }
    void dfs(vector<int>& coins, int amount,int sum,int s){
        if(sum >= minsum || (sum + amount / coins[s] >= minsum)) 
            return;//剪枝
        if(amount == 0) {
            minsum = min(minsum,sum);
            return;
        }
        for(int i = s;i >= 0;--i){
            if(amount < coins[i]) 
                continue;//剪枝
            dfs(coins,amount-coins[i],sum+1,i);
        }
    }
};
```