
给出一个区间的集合，请合并所有重叠的区间。

示例 1:

输入: [ [1,3],[2,6],[8,10],[15,18] ]
输出: [ [1,6],[8,10],[15,18] ]
解释: 区间 [1,3] 和 [2,6] 重叠, 将它们合并为 [1,6].

示例 2:

输入: [ [1,4],[4,5] ]
输出: [ [1,5] ]
解释: 区间 [1,4] 和 [4,5] 可被视为重叠区间。

## 解答
```
/**
 * Definition for an interval.
 * struct Interval {
 *     int start;
 *     int end;
 *     Interval() : start(0), end(0) {}
 *     Interval(int s, int e) : start(s), end(e) {}
 * };
 */
class Solution {
public:
    vector<Interval> merge(vector<Interval>& intervals) {
        if(intervals.size() < 2) return intervals;
        //按照头部排序
        sort(intervals.begin(), intervals.end(),[](Interval a,Interval b) {
            return a.start < b.start;
        });
        
        vector<Interval> ans;
        Interval temp=intervals[0];
        for(int i=1;i<intervals.size();i++) {
            //判断temp区间是否包括i的前端
            if(temp.end >= intervals[i].start) {
                //temp区间是否包上了i的区间
                if(temp.end < intervals[i].end) {
                    temp.end = intervals[i].end;
                }
            } else {
                ans.push_back(temp);
                temp = intervals[i];
            }
        }
        ans.push_back(temp);
        return ans;
    }
};
```