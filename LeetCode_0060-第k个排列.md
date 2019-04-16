
给出集合 [1,2,3,…,n]，其所有元素共有 n! 种排列。

按大小顺序列出所有排列情况，并一一标记，当 n = 3 时, 所有排列如下：

    "123"
    "132"
    "213"
    "231"
    "312"
    "321"

给定 n 和 k，返回第 k 个排列。

说明：

    给定 n 的范围是 [1, 9]。
    给定 k 的范围是[1,  n!]。

示例 1:

输入: n = 3, k = 3
输出: "213"

示例 2:

输入: n = 4, k = 9
输出: "2314"

## 解答
#### 方法一
首先将n个字符放入字符数组里面，然后利用数学方法k/(n-1)!获得当前位置字符，将已使用的字符去除并更新k与阶乘大小，从剩下排序字符中寻找下一位置字符。
```
class Solution {
public:
    string getPermutation(int n, int k) {
        if(n==1)
            return "1";
        int cn = 1;
        string ans = "";
        vector<char> s(n);
        s[0] = '1';
        for(int i=1;i<n;i++) {
            cn *= i;
            s[i] = '0'+i+1;
        }
        
        for(int i=0;i<n;i++) {
            int tmp = k / cn;
            if(k % cn == 0 && tmp > 0) {
                tmp -= 1;
            }
            ans += s[tmp];
            s.erase(s.begin() + tmp);
            if(tmp > 0){
                k -= tmp * cn;
            }
            if(i < n-1)
                cn /= (n-i-1);
        }
        return ans;
    }
};
```

#### 方法二：康拓展开

```
class Solution {
public:
    string getPermutation(int n, int k) {
        string res;
        string num = "123456789";
        vector<int>f(n,1);
        //求n!
        for(int i = 1;i< n;i++) {
            f[i] =  f[i-1] * i;
        }
        int temp = k-1;
        for(int i = n;i>=1;--i) {
            int j = temp / f[i-1];
            temp %= f[i-1];
            res.push_back(num[j]);
            num.erase(j,1);
        }
        return res;
    }
};
```