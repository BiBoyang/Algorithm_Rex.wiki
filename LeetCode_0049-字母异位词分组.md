
给定一个字符串数组，将字母异位词组合在一起。字母异位词指字母相同，但排列不同的字符串。

示例:

输入: ["eat", "tea", "tan", "ate", "nat", "bat"],
输出:
[
  ["ate","eat","tea"],
  ["nat","tan"],
  ["bat"]
]

说明：

    所有输入均为小写字母。
    不考虑答案输出的顺序。

## 解答
```
class Solution {
public:
    vector<vector<string>> groupAnagrams(vector<string>& strs) {
        unordered_map<string, vector<string>> stringMap;
        for(int i = 0; i < strs.size(); i++) {
            string tmp = strs[i];
            //给每个字符串排序
            sort(tmp.begin(), tmp.end());
            //排序后插入对应的
            stringMap[tmp].push_back(strs[i]);
        }
        vector<vector<string>> ans(0);
        for(auto val: stringMap){
            //second指的是value
            ans.push_back(val.second);
        }
        return ans; 
    }
};
```