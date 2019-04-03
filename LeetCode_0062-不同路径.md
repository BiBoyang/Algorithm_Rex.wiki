
一个机器人位于一个 m x n 网格的左上角 （起始点在下图中标记为“Start” ）。

机器人每次只能向下或者向右移动一步。机器人试图达到网格的右下角（在下图中标记为“Finish”）。

问总共有多少条不同的路径？

![a](https://assets.leetcode-cn.com/aliyun-lc-upload/uploads/2018/10/22/robot_maze.png)

例如，上图是一个7 x 3 的网格。有多少可能的路径？

说明：m 和 n 的值均不超过 100。

示例 1:

输入: m = 3, n = 2
输出: 3
解释:
从左上角开始，总共有 3 条路径可以到达右下角。
1. 向右 -> 向右 -> 向下
2. 向右 -> 向下 -> 向右
3. 向下 -> 向右 -> 向右

示例 2:

输入: m = 7, n = 3
输出: 28


## 解答

#### 方法一
我们可以把结果列成一个表格。

| 1 |1  | 1 | 1 | 1 | 1 | 1 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 2 | 3 | 4 | 5 | 6 |7  |
| 1 | 3 | 6 | 10 | 15 | 21 | 28 |
| 1 | 4 | 10 | 20 | 35 | 56 | 84 |

通过查看这个规律，我们可以很明确的发现，list[6,3]的值等于其左边和上边元素的和。
时间复杂度为O(mn)。
```
class Solution {
public:
    int uniquePaths(int m, int n) {
		vector<vector<int> > ways(m, vector<int>(n, 1));
		for (int i = 1; i < m; ++i) {
			for (int j = 1; j < n; ++j) {
				ways[i][j] = way[i - 1][j] + ways[i][j - 1];
			}
		}
		return ways[m - 1][n - 1];
    }
};
```

#### 方法二
我们也可以继续观察这个数组，发现可以直接使用一个一维数组来组合。数组中的值直接来表示行/列中最后一个值的大小，计算完成之后，数组的最后一位就是结果。
```
class Solution {
public:
    int uniquePaths(int m, int n) {
		vector<int> ways(n);
        for(int i = 0;i< n;i++) {
            ways[i] = 1;
        }
        for(int i = 1;i< m;i++) {
            for(int j = 1;j<n;j++) {
                ways[j] = ways[j-1] + ways[j];
            }   
        }
        return ways[n-1];
    }
};
```