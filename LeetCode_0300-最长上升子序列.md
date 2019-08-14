
给定一个无序的整数数组，找到其中最长上升子序列的长度。

示例:

输入: [10,9,2,5,3,7,101,18]
输出: 4 
解释: 最长的上升子序列是 [2,3,7,101]，它的长度是 4。

说明:

    可能会有多种最长上升子序列的组合，你只需要输出对应的长度即可。
    你算法的时间复杂度应该为 O(n2) 。

进阶: 你能将算法的时间复杂度降低到 O(n log n) 吗?

## 解答
#### 方法一：动态规划
```
class Solution {
public:
    int lengthOfLIS(vector<int>& nums) {
        //我们最开始应该想到动态规划
        int len = nums.size();
        if(len == 0) {
            return 0;
        }
        int maxLen = 1;
        vector<int> res(len,1);
        for(int i = 1;i < len;i++) {
            for(int j = 0;j < i;j++) {
                if(nums[i] > nums[j]) {
                    res[i] = max(res[i],res[j] + 1);
                }
            }
            maxLen = max(maxLen,res[i]);
        }
        return maxLen;
    }
};
```

#### 方法二：二分查找
```
class Solution {
public:
    int binary_search(vector<int> &array,int left,int right,int goal) {
        int mid;
        if(goal > array[right]) {
            return right + 1;
        }
        while(left < right) {
            mid = (left + right) / 2;
            if(goal > array[mid]) {
                left = mid + 1;
            } else {
                right = mid;
            }
        }
        return left;
    }
    int lengthOfLIS(vector<int>& nums) {
        if(nums.size() == 0) {
            return 0;
        }
        int len = nums.size();
        vector<int> end(len+1,0);
        end[1] = nums[0];
        int res = 1;
        for(int i = 1;i < len;++i){
            int pos = binary_search(end,1,res,nums[i]);
            end[pos]=nums[i];
            if(pos>res) res=pos;
        }
        return res;
    }
};
```