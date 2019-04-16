
反转一个单链表。

示例:

输入: 1->2->3->4->5->NULL
输出: 5->4->3->2->1->NULL

## 解答
#### 方法一：迭代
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
    ListNode* reverseList(ListNode* head) {
        if(head == NULL) return NULL;
        //第二个节点
        ListNode *p1 = head->next;
        //第三个节点
        ListNode *p2 = NULL;
        head->next = NULL;
        while(p1){      
            //第三个节点指向第二个节点
            p2 = p1->next;
            //第二个节点指向第一个节点，进行翻转
            p1->next = head;
            //首节点后移
            head = p1;
            //向后移
            p1 = p2;
        }
        return head;
    }
};
```

#### 方法二：递归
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
    ListNode* reverseList(ListNode* head) {
        //递归法
        if(head == NULL || head->next == NULL) return head;        
        
        /*
        * 反转以第二个结点为头的子链表
        * 持续将head后移，直到尾节点
        */
        ListNode *new_head = reverseList(head->next); 
        // head->next 此时指向子链表的最后一个结点
        // 将之前的头结点放入子链尾
        head->next->next = head;
        head->next = NULL;
        return new_head;
    }
};
```