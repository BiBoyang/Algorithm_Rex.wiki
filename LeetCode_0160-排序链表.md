
编写一个程序，找到两个单链表相交的起始节点。

## 解答

#### 方法一


定义两个指针, 第一轮让两个到达末尾的节点指向另一个链表的头部, 最后如果相遇则为交点(在第一轮移动中恰好抹除了长度差)
两个指针等于移动了相同的距离, 有交点就返回, 无交点就是各走了两条指针的长度
       
```
/*
 * Definition for singly-linked list.
 * struct ListNode {
 *     int val;
 *     ListNode *next;
 *     ListNode(int x) : val(x), next(NULL) {}
 * };
 */
class Solution {
public:
    ListNode *getIntersectionNode(ListNode *headA, ListNode *headB) {
        if(headA == NULL || headB == NULL) return NULL;
        ListNode *pA = headA,*pB = headB;
        while(pA != pB) {
            if(pA == NULL) {
                pA = headB;
            } else {
                pA = pA->next;
            }
            if(pB == NULL) {
                pB = headA;
            } else {
                pB = pB->next;
            }
        }
        return pA;
    }
};      
```

#### 方法二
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
    ListNode *getIntersectionNode(ListNode *headA, ListNode *headB) {
    ListNode *a = headA;
    ListNode *b = headB;
    ListNode *tmp = NULL;
    int len_a =0;
    int len_b =0;
    //计算链表a的长度
    while(a) {
        if (a->next) {
            a = a->next;
        } else {
            break;
        }
        len_a++;
    }
    //计算链表b的长度
    while(b) {
        if (b->next) {
            b = b->next;
        } else {
            break;
        }
        len_b++;
    }
  //调整两个链表长度
    a = headA;
    b = headB;
    if (len_a > len_b) {
        int times = len_a - len_b;
        while(times--) {
            a = a->next;
        }
    } else {
        int times = len_b - len_a;
        while(times--) {
            b = b->next;
        }
        
    }
    
    //遍历找出入口
    while (a && b) {
        if(a == b){
           tmp = a;
            break;
        }
        a = a->next;
        b = b->next;
    }
    return tmp;
    }
};
```