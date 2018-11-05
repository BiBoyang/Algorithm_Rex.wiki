输入一个字符串,按字典序打印出该字符串中字符的所有排列。例如输入字符串abc,则打印出由字符a,b,c所能排列出来的所有字符串abc,acb,bac,bca,cab和cba。
## 思路
开始，将所有可能出现在第一个位置的字符和后边的所有字符进行交换。
然后固定第一个字符，求后边所有字符的排列。
```
//pStr 字符串的第一个字符；pBegin 操作的第一个字符串
void Permutation1(char* pStr, char* pBegin)
{
    if(*pBegin == '\0')
    {
        printf("%s\n", pStr);
        //等到pBegin指向末尾，算是结束
    }
    else
    {
        for(char *pCh = pBegin; *pCh != '\0'; ++ pCh)
        {
            //pCH向后递归
            char temp = *pCh;
            *pCh = *pBegin;
            *pBegin = temp;
            
            Permutation1(pStr, pBegin + 1);//执行递归操作
            
            temp = *pCh;
            *pCh = *pBegin;
            *pBegin = temp;
        }
    }
}

void Permutation(char* pStr)
{
    if(pStr == nullptr)
        return;
    
    Permutation1(pStr, pStr);
}


```