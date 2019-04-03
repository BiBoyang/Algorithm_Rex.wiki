
给定一个数组 nums 和一个值 val，你需要原地移除所有数值等于 val 的元素，返回移除后数组的新长度。

不要使用额外的数组空间，你必须在原地修改输入数组并在使用 O(1) 额外空间的条件下完成。

元素的顺序可以改变。你不需要考虑数组中超出新长度后面的元素。

示例 1:

给定 nums = [3,2,2,3], val = 3,

函数应该返回新的长度 2, 并且 nums 中的前两个元素均为 2。

你不需要考虑数组中超出新长度后面的元素。

示例 2:

给定 nums = [0,1,2,2,3,0,4,2], val = 2,

函数应该返回新的长度 5, 并且 nums 中的前五个元素为 0, 1, 3, 0, 4。

注意这五个元素可为任意顺序。

你不需要考虑数组中超出新长度后面的元素。

## 解答
#### 方法一

设置一个指针，遍历数组。
当遇到对应值的元素时，直接跳过；如果不是对应值的元素，就把指针对应的位置放上遍历到的值。
```
class Solution {
public:
    int removeElement(vector<int>& nums, int val) {
        int j = 0;
        for(int i = 0;i< nums.size();i++) {            
            if(nums[i] != val) {            
                nums[j] = nums[i];
                j++;
            }
        }
        return j;
    }
};
```

#### 方法二
左右双指针法。如果遇到对应的元素，则将最后一位调换到当前位置，并重新在此位置开始计算。
```
class Solution {
public:
    int removeElement(vector<int>& nums, int val) {
        int i = 0;
        int len = nums.size();
        while(i< len) {
            if(nums[i] == val) {
                nums[i] = nums[len-1];
                len--;
            } else {
                i++;
            }
        }
        return len;
    }
};
```