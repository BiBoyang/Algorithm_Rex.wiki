
给定一个整数数组 nums ，找到一个具有最大和的连续子数组（子数组最少包含一个元素），返回其最大和。

示例:

> 输入: [-2,1,-3,4,-1,2,1,-5,4],
输出: 6
解释: 连续子数组 [4,-1,2,1] 的和最大，为 6。

进阶:

如果你已经实现复杂度为 O(n) 的解法，尝试使用更为精妙的分治法求解。

## 答案
#### 动态规划法
给出数组array[ ]，假定 f(i)代表array数组中以array[ i ]元素结尾的子数组的最大和，则可推得动态转换方程为
>    f(i) = f(i - 1) > 0 ? f(i - 1) + array[ i ] : array[ i ]；
穷举所有的f( i )，返回最大的一个。

```
class Solution {
public:
    int maxSubArray(vector<int>& nums) {
                
        vector<int> max_add(nums.size());
        max_add[0] = nums[0];
        int result = nums[0];
        for(int i = 1; i < nums.size(); i ++) {
            if(max_add[i-1] > 0 ) {
                max_add[i] = max_add[i - 1] + nums[i];
            } else {
                max_add[i] = nums[i];
            }
			result = max(result, max_add[i]); 
		}
		return result;
    }
};
```

#### 分治法
假设数组下标有效范围是 **left** 到 **right** ,将数组分为左半部分下标为（left，mid-1）和右半部分下标为(mid+1，right
)以及中间元素下标为mid，接下来递归求出左半部分的最大子序和：**leftNum = divide(nums,left,mid-1)**; 右半部分最大子序和**rightNum = divide(nums,mid+1,right)**;

接下来再将左半部分右边界，右半部分左边界以及中间元素nums[mid]整合，用了两个循环，先整合左半部分右边界和中间值，再将整合结果与右半部分左边界整合得到整合以后的最大子序和max_num，最后返回max_num，left,right的最大值即是要求的最大子序和。
这个的时间复杂度，经过和朋友的研究，发现其实还是O(n)。
```
class Solution {
public:
    int maxSubArray(vector<int>& nums) {
        //使用分治法
        if(nums.size() == 0)
            return 0;
        return divide(nums,0,nums.size()-1);
    }
    int divide(vector<int>& nums,int left,int right) {
        //这里表示
        if(left > right)
            return INT_MIN;
        if(left == right)
            return nums[left];
        //中位数序号
        int mid = (left + right) / 2;
        //左半边递归求最大
        int leftNum = divide(nums, left, mid - 1);
        //右半边递归求最大
        int rightNum = divide(nums, mid + 1, right);
        //包含中位数大小的总量
        int t = nums[mid];
        //最大量
        int maxNums = nums[mid];
        //左半边循环
        for(int i = mid - 1;i >= left;i--) {
            t = t + nums[i];
            maxNums = max(maxNums,t);
        }
        t = maxNums;
        
        for(int i = mid + 1;i <= right;i++) {
            t = t +nums[i];
            maxNums = max(maxNums,t);
        }
        return max(max(leftNum,rightNum),maxNums);
    }
};
```