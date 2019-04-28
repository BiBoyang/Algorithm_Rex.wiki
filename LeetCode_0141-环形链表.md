
给定一个链表，判断链表中是否有环。

为了表示给定链表中的环，我们使用整数 pos 来表示链表尾连接到链表中的位置（索引从 0 开始）。 如果 pos 是 -1，则在该链表中没有环。

## 解答
#### 方法一
哈希法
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
    bool hasCycle(ListNode *head) {
        //哈希法
        unordered_set<ListNode*>hashSet;
        while(head) {
            if(hashSet.count(head) > 0){
                return true;
            }else{
                hashSet.insert(head);
            }
            head = head->next;
        }
        return false;
    }
};
```
#### 方法二
快慢双指针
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
    bool hasCycle(ListNode *head) {
        ListNode *left = head, *right = head;
        if(head == NULL) return false;
        while(left->next != NULL && right->next != NULL && right->next->next != NULL) {
            left = left->next;
            right = right->next->next;
            if(left->val == right->val) {
                return true;
            }
        }
        return false;
    }
};
```

