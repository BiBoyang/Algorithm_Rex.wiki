
给定两个以字符串形式表示的非负整数 num1 和 num2，返回 num1 和 num2 的乘积，它们的乘积也表示为字符串形式。

示例 1:

输入: num1 = "2", num2 = "3"
输出: "6"

示例 2:

输入: num1 = "123", num2 = "456"
输出: "56088"

说明：

>    num1 和 num2 的长度小于110。
>    num1 和 num2 只包含数字 0-9。
>    num1 和 num2 均不以零开头，除非是数字 0 本身。
>    不能使用任何标准库的大数类型（比如 BigInteger）或直接将输入转换为整数来处理。

## 解答     
```
     /**
        num1的第i位(高位从0开始)和num2的第j位相乘的结果在乘积中的位置是[i+j, i+j+1]
        例: 123 * 45,  123的第1位 2 和45的第0位 4 乘积 08 存放在结果的第[1, 2]位中
          index:    0 1 2 3 4  
              
                        1 2 3
                    *     4 5
                    ---------
                          1 5
                        1 0
                      0 5
                    ---------
                      0 6 1 5
                        1 2
                      0 8
                    0 4
                    ---------
                    0 5 5 3 5
        这样我们就可以单独都对每一位进行相乘计算把结果存入相应的index中        
        **/
     class Solution {
public:
    string multiply(string num1, string num2) {
        int len1 = num1.size();
        int len2 = num2.size();
        int value[len1+len2] = {0};  //用来存放乘积，最后的结果的位数不可能超过len1+len2
        //乘法运算
        for (int i = len1 - 1; i >= 0; i--) {
            for (int j = len2 - 1; j >= 0; j--) {
                //此处很巧妙，对应位乘完后相加，并始终不进位
                value[i + j + 1] += (num1[i] - '0') * (num2[j] - '0');  
            }
        }
        // 处理进位
        int carry = 0;
        for (int i = len1+len2 - 1; i >= 0; i--) {
            value[i] += carry;
            carry = value[i] / 10;
            value[i] %= 10;
        }
        //处理最前端的0
        int beginIndex = 0;
        while (beginIndex < len1+len2 - 1 && value[beginIndex] == 0) {
            beginIndex++;
        }
        //从非0开始
        string re;
        char tp;
        for(int i=beginIndex;i<len1+len2;i++){
            tp = '0'+value[i];
            re = re+tp;
        }
        return re;
    }
};
    
     ```   
