给定一个整数数组 nums，其中恰好有两个元素只出现一次，其余所有元素均出现两次。 找出只出现一次的那两个元素。

**示例** :

输入: [1,2,1,3,2,5]
输出: [3,5]

**注意**：
> 1.结果输出的顺序并不重要，对于上面的例子， [5, 3] 也是正确答案。
> 2.你的算法应该具有线性时间复杂度。你能否仅使用常数空间复杂度来实现？

## 解答
## 排序法
我们可以先去讲数组进行排序，然后再去进行比对
```
class Solution {
public:
    vector<int> singleNumber(vector<int>& nums) {
        vector<int> res;
        int n=nums.size();
        sort(nums.begin(),nums.end());
        if(nums[0]!=nums[1])
            res.push_back(nums[0]);
        if(nums[n-1]!=nums[n-2])
            res.push_back(nums[n-1]);
        for(int i=1;i<n-1;i++) {
            if(nums[i]!=nums[i-1]&&nums[i]!=nums[i+1])
                res.push_back(nums[i]);
        }
        return res;
    }
};
```

## 异或法
我们明白一个道理，数组中所有数字做异或运算的话，因为只有两个元素出现过一次，所以最后异或运算的结果为两个单独的元素异或的结果。
在两个数位运算的结果之中，毕然至少有一个是1一个是0。
(说实话我现在也没弄明白。。。

```
class Solution {
public:
    vector<int> singleNumber(vector<int>& nums) {
    int a = 0, b = 0, axorb = 0, mask = 0x1;
    for (auto x : nums) {
        axorb ^= x;
    }
    for (; (axorb & 0x1) == 0; axorb >>= 1) {
        mask <<= 1;
    }
    for (auto x : nums) {
        if (x & mask) {
            a ^= x;
        } else{
            b ^= x;
        }
    }
    return {a,b};
    }
};
```