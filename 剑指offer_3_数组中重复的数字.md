## 哈希法
```
class Solution {
public:
// 参数:
//        numbers:     一个整数数组
//        length:      数组的长度
//        duplication: (输出) 数组中的一个重复的数字
// 返回值:
//        true  - 输入有效，并且数组中存在重复的数字
//        false - 输入无效，或者数组中没有重复的数字

bool duplicate(int numbers[], int length, int* duplication) {
        if(numbers==NULL||length==0) return 0;
        int hashTable[255]={0};//创建hash
        
        for(int i=0;i<length;i++)
        {
        //遍历添加hash
            hashTable[numbers[i]]++;
        }
        int count=0;
        for(int i=0;i<length;i++)
        {
        //遍历判断hash是否存在
            if(hashTable[numbers[i]]>1)
            {
                duplication[count++]=numbers[i];
                //break;
                return true;
            }
        }
        return false;
    }
};
```
从头到尾扫描数组的每个数字，如果哈希里没有这个数组，就加入，如果有了，就重复了。
空间上要创建一个hash，空间复杂度为O(n)，不过时间复杂度为O(n)。

## 时间复杂度为O(n)的方法 
我们可以注意到这个数组中的数字都在 `0~ n-1`的范围里，如果这个数组没有重复的数字，那个当数组排序之后数字i将出现在下标i的位置。
我们处理这个数组，先排序。
从头到尾扫描数组，当遇到下标为i的数字时，比较这个数字的值（m）是不是i，如果是则继续往下，如果不是则拿它和第m的数字比较。如果数字它和第m个数字相等，则找到了一个重复的数字；如果不相等，则交换。
```
bool duplicate(int numbers[], int length, int* duplication)
{
    //判断数组是否为空
    if(numbers == nullptr || length <= 0)
        return false;

    for(int i = 0; i < length; ++i)
    {
    //判断是否符合题意
        if(numbers[i] < 0 || numbers[i] > length - 1)
            return false;
    }
    //遍历数组进行交换
    for(int i = 0; i < length; ++i)
    {
        while(numbers[i] != i)
        {
            if(numbers[i] == numbers[numbers[i]])
            {
                *duplication = numbers[i];
                return true;
            }

            int temp = numbers[i];
            numbers[i] = numbers[temp];
            numbers[temp] = temp;
        }
    }

    return false;
}
```

# 不修改数组的玩法
上面的这个实际上是通过修改数组来完成的。我们想一个不修改数组的方法。

```
int getDuplication(const int* numbers, int length)
{
    if(numbers == nullptr || length <= 0)
        return -1;

    int start = 1;
    int end = length - 1;
    //二分，时间复杂度为O(logn)
    while(end >= start)
    {
        int middle = ((end - start) >> 1) + start;
        int count = countRange(numbers, length, start, middle);
        if(end == start)
        {
            if(count > 1)
                return start;
            else
                break;
        }

        if(count > (middle - start + 1))
            end = middle;
        else
            start = middle + 1;
    }
    return -1;
}
//时间复杂度为O(n)
int countRange(const int* numbers, int length, int start, int end)
{
    if(numbers == nullptr)
        return 0;

    int count = 0;
    for(int i = 0; i < length; i++)
        if(numbers[i] >= start && numbers[i] <= end)
            ++count;
    return count;
}
```

这个算虽然不需要修改数组，但是在时间复杂度上不如前两种。实际中其实还是推荐第一种，空间换时间还是比较多的