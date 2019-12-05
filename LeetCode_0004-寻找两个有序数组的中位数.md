给定两个大小为 m 和 n 的有序数组 nums1 和 nums2。

请你找出这两个有序数组的中位数，并且要求算法的时间复杂度为 O(log(m + n))。

你可以假设 nums1 和 nums2 不会同时为空。

示例 1:

nums1 = [1, 3]
nums2 = [2]

则中位数是 2.0

示例 2:

nums1 = [1, 2]
nums2 = [3, 4]

则中位数是 (2 + 3)/2 = 2.5

## 解答
```C++
class Solution { 
    public: 
    double findMedianSortedArrays(vector<int>& nums1, vector<int>& nums2) {
        int m = nums1.size(), n = nums2.size(); 
        //一定把大的那个数组放到前边，使得m是大数组的大小，n是小数组的大小
        if (m < n) 
            return findMedianSortedArrays(nums2, nums1); 
        //小的那个数组为空的情况
        if (n == 0) {
            return ((double)nums1[(m - 1) / 2.0] + (double)nums1[m / 2]) / 2.0;
        }
        //设置
        int left = 0, right = n * 2; 
        while (left <= right) { 
            int mid2 = (left + right) / 2; 
            int mid1 = m + n - mid2;
            
            double L1,L2,R1,R2;
            if(mid1 == 0) {
                L1 = INT_MIN;
            } else {
                L1 = nums1[(mid1 - 1) / 2];
            }
            
            if(mid2 == 0) {
                L2 = INT_MIN;
            } else {
                L2 = nums2[(mid2 - 1) / 2];
            }
            
            if(mid1 == m * 2) {
                R1 = INT_MAX;
            } else {
                R1 = nums1[mid1 / 2];
            }
            
            if(mid2 == n*2) {
                R2 = INT_MAX;
            } else {
                R2 = nums2[mid2 / 2];
            }

            
            if (L1 > R2) 
                left = mid2 + 1; 
            else if (L2 > R1) 
                right = mid2 - 1; 
            else 
                return (max(L1, L2) + min(R1, R2)) / 2; 
        } 
        return -1; 
    }
};

```