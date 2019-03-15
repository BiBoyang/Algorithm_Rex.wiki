在一个给定的数组nums中，总是存在一个最大元素 。

查找数组中的最大元素是否至少是数组中每个其他数字的两倍。

如果是，则返回最大元素的索引，否则返回-1。

## 解答
求出最大和第二大，比较。
```
class Solution {
public:
    int dominantIndex(vector<int>& nums) {
        if(nums.empty())
            return 0;
        int FirstMax = 0;
        int SecondMax = 0;
        int MaxIndex = 0;
        for(int i = 0;i<nums.size();i++) {
            if(nums[i] > FirstMax) {
                SecondMax = FirstMax;
                FirstMax = nums[i];
                MaxIndex = i;
            } else {
                if(nums[i] > SecondMax) {
                    SecondMax = nums[i];
                }
            }
        }
        
        if(FirstMax >= SecondMax * 2) {
            return MaxIndex;
        } else {
            return -1;   
        }
    }
};
```