
给定一个只包含数字的字符串，复原它并返回所有可能的 IP 地址格式。

示例:

> 输入: "25525511135"
> 输出: ["255.255.11.135", "255.255.111.35"]

## 解答
#### 方法一
暴力枚举
```
class Solution {
public:
    vector<string> restoreIpAddresses(string s) {
        vector<string> res;
        for (int a = 1; a < 4; ++a) {
            for (int b = 1; b < 4; ++b) {
                for (int c = 1; c < 4; ++c) { 
                    for (int d = 1; d < 4; ++d) {
                        if (a + b + c + d == s.size()) {
                            int A = stoi(s.substr(0, a));
                            int B = stoi(s.substr(a, b));
                            int C = stoi(s.substr(a + b, c));
                            int D = stoi(s.substr(a + b + c, d));
                            if (A <= 255 && B <= 255 && C <= 255 && D <= 255) {
                                string t = to_string(A) + "." + to_string(B) + "." + to_string(C) + "." + to_string(D);
                                if (t.size() == s.size() + 3)
                                    res.push_back(t);
                            }
                        }
                    } //for d
                }//for c
            }//for b              
        }//for a
    
        return res;
    }
};
```

#### 方法二
回溯法
```
class Solution {
public:
    vector<string> restoreIpAddresses(string s) {
        vector<string> res;
        helper(s, 0, "", res);
        return res;
    }
    void helper(string s, int n, string out, vector<string>& res) {
        if (n == 4) {
            if (s.empty()) res.push_back(out);
        } else {
            for (int k = 1; k < 4; ++k) {
                if (s.size() < k) break;
                int val = atoi(s.substr(0, k).c_str());
                if (val > 255 || k != to_string(val).size()) continue;
                helper(s.substr(k), n + 1, out + s.substr(0, k) + (n == 3 ? "" : "."), res);
            }
        }
    }
};
```
// atoi()：将字符串转换为整型值。
//c_str：它返回当前字符串的首字符地址