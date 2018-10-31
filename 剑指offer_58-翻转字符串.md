## 单词翻转
输入`biboyang`,输出`gnayobib`

```
class Solution {
public:
    
    string reverseString(string s) {
        
        int left = 0;
        int right = s.size() - 1;
        //使用循环语句，先将两端的调换
        while (left < right)
         {
            char t = s[left];
            s[left++] = s[right];
            s[right--] = t;
        }
        return s;
    }
};

```

时间复杂度为O(n)。

## “I am a student”转为“ student. a am I”

比较简单的方式是，翻转两次。整体翻转一次，单个单词翻转一次。这里两次翻转前后顺序可以随意。
代码如下，先进行单词翻转
```
class Solution {
public:
    string ReverseSentence(string str) {
        int size = str.size();
        if(size == 0) 
            return "";
        int mark=0;
        str += ' ';
        for(int i = 0; i < size+1; ++i){
            if(str[i] == ' '){
                ReverseWord(str, mark, i-1);
                mark = i+1;
            }
        }
        str = str.substr(0, size);
        ReverseWord(str, 0, size-1);
        return str;
    }
    void ReverseWord (string &str, int l, int r){
        while(l < r){
            swap(str[l], str[r]);
            ++l;
            --r;
        }
    }
};
```
先进行整体翻转：
```
void Reverse(char *pBegin,char *pEnd)
{
    if (pBegin == nullptr || pEnd == nullptr)
    {
        return;
    }
    while (pBegin < pEnd)
    {
        char temp = *pBegin;
        *pBegin = *pEnd;
        *pEnd = temp;
        pBegin ++;
        pEnd --;
    }
}

char* ReverseSentence(char *pData)
{
    if(pData == nullptr)
        return nullptr;
    
    char *pBegin = pData;
    
    char *pEnd = pData;
    while(*pEnd != '\0')
        pEnd ++;
    pEnd--;
    
    Reverse(pBegin, pEnd);
    
    pBegin = pEnd = pData;
    while(*pBegin != '\0')
    {
        if(*pBegin == ' ')
        {
            pBegin ++;
            pEnd ++;
        }
        else if(*pEnd == ' ' || *pEnd == '\0')
        {
            Reverse(pBegin, --pEnd);
            pBegin = ++pEnd;
        }
        else
        {
            pEnd ++;
        }
    }
    
    return pData;
}
```

## 左转字符串
输入“abcdefg”和“2”，输出“cdefgab”。
同样，两次翻转可以解决这个问题。
```
char* LeftRotateString(char* pStr, int n)
{
    if(pStr != nullptr)
    {
        int nLength = static_cast<int>(strlen(pStr));
        if(nLength > 0 && n > 0 && n < nLength)
        {
            char* pFirstStart = pStr;
            char* pFirstEnd = pStr + n - 1;
            char* pSecondStart = pStr + n;
            char* pSecondEnd = pStr + nLength - 1;
            //翻转
            Reverse(pFirstStart, pFirstEnd);
            Reverse(pSecondStart, pSecondEnd);
            Reverse(pFirstStart, pSecondEnd);
        }
    }

    return pStr;
}
```