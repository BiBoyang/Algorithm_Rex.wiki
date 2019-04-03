
将两个有序链表合并为一个新的有序链表并返回。新链表是通过拼接给定的两个链表的所有节点组成的。 

示例：

输入：1->2->4, 1->3->4
输出：1->1->2->3->4->4


## 解答
#### 方法一
归并排序
```
/**
 * Definition for singly-linked list.
 * struct ListNode {
 *     int val;
 *     ListNode *next;
 *     ListNode(int x) : val(x), next(NULL) {}
 * };
 */
class Solution {
public:
    ListNode* mergeTwoLists(ListNode* l1, ListNode* l2) {
        if (l1 == NULL)
            return l2;
        if (l2 == NULL) 
            return l1;
        //归并排序的第三者
        ListNode *res = NULL;
        
        if(l1->val < l2->val) {
            res = l1;
            res->next = mergeTwoLists(l1->next,l2);  
        } else {
            res = l2;
            res->next = mergeTwoLists(l2->next,l1);
        }
        return res;
    }
};
```

#### 方法二

经过冬瓜提醒，还可以使用最小堆来处理，时间复杂度也是NlogN

```
/**
 * Definition for singly-linked list.
 * struct ListNode {
 *     int val;
 *     ListNode *next;
 *     ListNode(int x) : val(x), next(NULL) {}
 * };
 */
class Solution {
public:
    ListNode* mergeTwoLists(ListNode* l1, ListNode* l2) {
        priority_queue<int,vector<int>,greater<int>>heap;
        //加堆
        while(l1) {
            heap.push(l1->val);
            l1 = l1 -> next;
        }        
        while(l2) {
            heap.push(l2->val);
            l2 = l2 -> next;
        }
        //归并排序的第三者
        ListNode *temp = new ListNode(0);
        ListNode *res = temp;
        while (!heap.empty()) {
            int t = heap.top();
            //创建下一个结点
            temp->next = new ListNode(t);
            //把指针指向下一个结点
            temp = temp->next;
            heap.pop();
        }
        return res->next;
    }
};
```