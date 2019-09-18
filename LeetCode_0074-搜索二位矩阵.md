
编写一个高效的算法来判断 m x n 矩阵中，是否存在一个目标值。该矩阵具有如下特性：
> * 每行中的整数从左到右按升序排列。
> * 每行的第一个整数大于前一行的最后一个整数。

**示例 1:**

> 输入:
matrix = [
  [1,   3,  5,  7],
  [10, 11, 16, 20],
  [23, 30, 34, 50]
]
target = 3
输出: true

**示例 2:**

> 输入:
matrix = [
  [1,   3,  5,  7],
  [10, 11, 16, 20],
  [23, 30, 34, 50]
]
target = 13
输出: false

## 答案
## 方法一：
右上角扫描法，确定右上角的点，如果目标数字比当年数字大，则向下；如果小，则向左。
      
> * 时间复杂度：O(m+n)
> * 空间复杂度：O(1)
```C++
class Solution {
public:
    bool searchMatrix(vector<vector<int>>& matrix, int target) {
        if (matrix.empty() || matrix[0].empty()) return false;
        int i = 0, j = matrix[0].size() - 1;
        while (i < matrix.size() && j >= 0) {
            if (matrix[i][j] == target) {
                return true;
            }
            if (matrix[i][j] > target) {
                j -- ;
            } else { 
                i ++ ;
            }
        }
        return false;
    }
};

```

## 方法二：
简单的分治法，把二维数组摊平，不停地进行二分直到找到对应的结果。        
> * 时间复杂度：O(log(mn))；       
> * 空间复杂度：O(1)；     

```C++
class Solution {
public:
    bool searchMatrix(vector<vector<int>>& matrix, int target) {
        if (matrix.empty() || matrix[0].empty()) 
            return false;
        int m = matrix.size(), n = matrix[0].size(), l= 0, r = m * n - 1;	
        //二分查找目标值
        while (l <= r) {
            int mid = l + (r - l) / 2;
            if (target < matrix[mid / n][mid % n])
                r = mid - 1;
            else if (target > matrix[mid / n][mid % n]) 
                l = mid + 1;
            else 
                return true;
        }
        return false;
    }
    int div
};
```