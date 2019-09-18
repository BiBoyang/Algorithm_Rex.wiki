
判断一个整数是否是回文数。回文数是指正序（从左向右）和倒序（从右向左）读都是一样的整数。

示例 1:

输入: 121
输出: true

示例 2:

输入: -121
输出: false
解释: 从左向右读, 为 -121 。 从右向左读, 为 121- 。因此它不是一个回文数。

示例 3:

输入: 10
输出: false
解释: 从右向左读, 为 01 。因此它不是一个回文数。

进阶:

你能不将整数转为字符串来解决这个问题吗？

## 解答
#### 方法一
转成字符串（虽然不可以，但是可以试一下）。
```C++
class Solution {
public:
    bool isPalindrome(int x) {
        string s = to_string(x);
        string sr = s;
        reverse(sr.begin(),sr.end());
        if(s == sr)
            return true;
        else
            return false;
    }
};
```