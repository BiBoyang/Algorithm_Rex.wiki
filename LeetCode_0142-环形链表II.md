
给定一个链表，返回链表开始入环的第一个节点。 如果链表无环，则返回 null。

为了表示给定链表中的环，我们使用整数 pos 来表示链表尾连接到链表中的位置（索引从 0 开始）。 如果 pos 是 -1，则在该链表中没有环。

说明：不允许修改给定的链表。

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
    ListNode *detectCycle(ListNode *head) {
        unordered_set<ListNode*> hashSet;
        while(head) {
            if(hashSet.count(head) > 0) {
                return head;
            }
            hashSet.insert(head);
            head = head->next;
        }
        return NULL;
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
    ListNode *detectCycle(ListNode *head) {
        if(head == NULL) return NULL;        
        ListNode* left = head;
        ListNode* right = head->next;
        while(right && left < right){
            left = left -> next;
            right = right -> next;
        }
        return right;
    }
};
```