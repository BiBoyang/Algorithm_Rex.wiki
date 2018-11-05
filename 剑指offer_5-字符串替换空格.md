先计算总长度：计算空格的数量乘以2加上文字数量。
然后由后至前开始替换。
这样的话，只会移动一次，所以时间复杂度为O(n)。

```
class Solution {
public:
	void replaceSpace(char *str,int length) {
        //判空
        if(str == NULL)
             return ;
         int CountOfBlanks = 0;
         int Originallength = 0;
         for(int i = 0;str[i]!='\0';i++)
             {
             Originallength++;
             if(str[i] ==' ')
                 ++CountOfBlanks;
         }
         int len =Originallength + 2 * CountOfBlanks;//字符串的实际长度
         if(len > length)
             return ;
          
         char *pStr1 = str + Originallength;//复制结束符‘\0’
         char *pStr2 = str + len;
        while(pStr1<pStr2)
            {
            if(*pStr1==' ')
                {
                *pStr2--='0';
                *pStr2--='2';
                *pStr2--='%';    
            }
            else
             {
                 *pStr2--=*pStr1;
            }
            --pStr1;
        }
	}
};
```