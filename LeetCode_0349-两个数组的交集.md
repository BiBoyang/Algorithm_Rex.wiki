给定两个数组，编写一个函数来计算它们的交集。

示例 1:

> 输入: nums1 = [1,2,2,1], nums2 = [2,2]
输出: [2]

示例 2:

>输入: nums1 = [4,9,5], nums2 = [9,4,9,8,4]
输出: [9,4]

说明:

>    输出结果中的每个元素一定是唯一的。
>    我们可以不考虑输出结果的顺序。

## 答案 
#### 哈希法
万事先hash。创建一个hash表，将第一个数组中的数字加入hash表中，然后将第二个数组中的元素去和hash表去做对比。
```
class Solution {
public:
    vector<int> intersection(vector<int>& nums1, vector<int>& nums2) {
        vector<int> res;
        unordered_set<int> hashset;
        for(int i = 0;i < nums1.size();++i) {
            hashset.insert(nums1[i]); 
        }
        for(int i = 0;i < nums2.size();++i) {
            if(hashset.count(nums2[i]) > 0) {
                hashset.erase(nums2[i]); //删除重复值
                res.push_back(nums2[i]); //找到相交元素
            }
        }
        return res;
    }
};
```
或者
```
class Solution {
public:
    vector<int> intersection(vector<int>& nums1, vector<int>& nums2) {
        vector<int> res;
        unordered_map<int, int> hashmap;
        for(int i = 0;i < nums1.size();++i) {
            hashmap[nums1[i]] == 1; 
        }
        for(int i = 0;i < nums2.size();++i) {
            if(hashmap.count(nums2[i]) == 1) {
                hashmap.erase(nums2[i]); //删除重复值
                res.push_back(nums2[i]); //找到相交元素
            }
        }
        return res;
    }
};
```

## 方法二：

先对两个进行排序
```
class Solution {
public:
    vector<int> intersection(vector<int>& nums1, vector<int>& nums2) {
        sort(nums1.begin(),nums1.end());
        sort(nums2.begin(),nums2.end());
        vector<int> v;
        int n1=nums1.size(),n2=nums2.size();
        int i=0,j=0;
        while(i<n1&&j<n2){
            if(nums1[i]<nums2[j])
                i++;
            else if(nums2[j]<nums1[i])
                j++;
            else {v.push_back(nums1[i]);
                  i++;j++;}
        }
        sort(v.begin(),v.end());
         if(!v.size())return v;
        for(int i=1;i<v.size();i++)
            if(v[i]==v[i-1])
            {
                v.erase(v.begin()+i);
                i--;
            }
        return v;
            
    }
};
```