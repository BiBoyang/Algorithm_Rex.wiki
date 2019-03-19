假设按照升序排序的数组在预先未知的某个点上进行了旋转。

( 例如，数组 [0,1,2,4,5,6,7] 可能变为 [4,5,6,7,0,1,2] )。

搜索一个给定的目标值，如果数组中存在这个目标值，则返回它的索引，否则返回 -1 。

你可以假设数组中不存在重复的元素。

你的算法时间复杂度必须是 O(log n) 级别。
```
示例 1:

输入: nums = [4,5,6,7,0,1,2], target = 0
输出: 4
```
```
示例 2:

输入: nums = [4,5,6,7,0,1,2], target = 3
输出: -1
```

## 答案
这个主要是考察 二分搜索。
我们可以列一个简单的数组来分析[0,1,2,4,5,6,7].

0　　1　　2　　 4　　5　　6　　7

7　　0　　1　　 2　　4　　5　　6

6　　7　　0　　 1　　2　　4　　5

5　　6　　7　　 0　　1　　2　　4

4　　5　　6　　7　　0　　1　　2

2　　4　　5　　6　　7　　0　　1

1　　2　　4　　5　　6　　7　　0
我们可以发现，这个数组总有一侧是排序的，并且如果是中间的数小于最右边的数，则表明右侧是排序的；如果中间的数大于最左边的数，则表明左侧是排序的。我们在有序的一侧内判断目标是否存在，以确定留那一边。

```
class Solution {
public:
    int search(vector<int>& nums, int target) {
        if (nums.size() == 0) 
            return -1;
        int left = 0, right = nums.size() - 1;
        while (left <= right) {
            int mid = (left + right) / 2;
            if (nums[mid] == target) {
                return mid;
            } else if (nums[mid] < nums[right]) {
                if (nums[mid] < target && nums[right] >= target) 
                    left = mid + 1;
                else 
                    right = mid - 1;
            } else {
                if (nums[left] <= target && nums[mid] > target) 
                    right = mid - 1;
                else 
                    left = mid + 1;
            }
        }
        return -1;
    }
};
```


