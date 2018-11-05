如果一个二叉树的一个节点有右节点，那么它的下一个节点是它的右子树中最左子节点。
如果节点没有右子树，且它是父节点的左子节点，那么下一个节点就是父节点。
如果一个节点既没有子树，并且还是父节点的右子节点，那么我们要沿着指向父节点的指针一直向上遍历，知道找到一个是它父节点的左子节点的节点。
```
/*
struct TreeLinkNode {
    int val;
    struct TreeLinkNode *left;
    struct TreeLinkNode *right;
    struct TreeLinkNode *next;
    TreeLinkNode(int x) :val(x), left(NULL), right(NULL), next(NULL) {
        
    }
};
*/
class Solution {
public:
    TreeLinkNode* GetNext(TreeLinkNode* pNode)
    {
        //先判空
        if(pNode == nullptr)
            return nullptr;
        
        TreeLinkNode *next = nullptr;//新建下一个子节点
        
        if(pNode->right != nullptr)//右节点不为空
        {
            TreeLinkNode *rightNode = pNode->right;
            while(rightNode -> left != nullptr)
                rightNode = rightNode -> left;
            next = rightNode;
        }
        else if(pNode -> next != nullptr)//没有右节点，向父节点遍历
        {
            TreeLinkNode *parentNode = pNode -> next;
            TreeLinkNode *currentNode = pNode;//当前节点是父节点的右节点
            while(parentNode != nullptr  && currentNode == parentNode->right)
            {
                currentNode = parentNode;
                parentNode = parentNode->next;
            }
            next = parentNode;
        }
        return next;
        
    }
};
```
