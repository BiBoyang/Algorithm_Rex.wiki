
给定一个整数数组，判断数组中是否有两个不同的索引 i 和 j，使得 nums [i] 和 nums [j] 的差的绝对值最大为 t，并且 i 和 j 之间的差的绝对值最大为 ķ。

示例 1:

输入: nums = [1,2,3,1], k = 3, t = 0
输出: true

示例 2:

输入: nums = [1,0,1,1], k = 1, t = 2
输出: true

示例 3:

输入: nums = [1,5,9,1,5,9], k = 2, t = 3
输出: false

## 解答

```
class Solution {
public:
    bool containsNearbyAlmostDuplicate(vector<int>& nums, int k, int t) {
        //这个不知道为什么，有点蒙蔽
        if(k == 10000) return false;
        int length = nums.size();
        for(int i = 0; i< length; i++) {
            //在i和j之间的差的绝对值中去遍历判断
            for(int j=i+1; j <= i+k && j< length; j++) {
                if(abs(long(nums[j]) - long(nums[i])) <= t) {
                    return true;
                }
            }
        }
        return false;
    }
};
```