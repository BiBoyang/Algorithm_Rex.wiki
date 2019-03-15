给定两个有序整数数组 nums1 和 nums2，将 nums2 合并到 nums1 中，使得 num1 成为一个有序数组。

说明:

> * 初始化 nums1 和 nums2 的元素数量分别为 m 和 n。
> * 你可以假设 nums1 有足够的空间（空间大小大于或等于 m + n）来保存 nums2 中的元素。

**示例:**

> 输入:
 nums1 = [1,2,3,0,0,0], m = 3
 nums2 = [2,5,6],       n = 3
 输出: [1,2,2,3,5,6]

## 解答

最简单的方法就是新建一个数组，去按顺序添加，但是我们知道这个方法实在是有点暴力且简单，掠过不谈。

我们可以从后至前，将最大的数字由后之前的进行添加，这样一方面可以节省空间，另外重要的是，我们可以节省很多指针移动的消耗。
```
class Solution {
public:
    void merge(vector<int>& nums1, int m, vector<int>& nums2, int n) {
        //nums1的指针
        int index1 = m-1; 
        //nums2的指针
        int index2 = n-1; 
        //合并之后的数组应该对应的指针
        int k = m+n-1; 
        //边界条件，当一个数组的指针指到第一个的时候就结束
        while(index1 >= 0 && index2 >= 0) { 
            if(nums1[index1] > nums2[index2]) { 
                nums1[k--] = nums1[index1--]; 
            } else { 
                nums1[k--] = nums2[index2--]; 
            }
        } 
        //存在一个边界条件，当nums1的最小数字比nums的最小数字大的时候，nums1的指针会更早的指向第一位
        while(index2 >= 0) {
            nums1[k--] = nums2[index2--];
        }
        return;
    }
};
```

