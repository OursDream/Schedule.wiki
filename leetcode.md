> ## Swap Nodes in Pairs  
> ### Difficulty:Medium

> > Given a linked list, swap every two adjacent nodes and return its head.

> > For example,
> > Given 1->2->3->4, you should return the list as 2->1->4->3.

> > Your algorithm should use only constant space. You may not modify the values in the list, only nodes itself can be changed. 


> Data Structure

>  Definition for singly-linked list.  

>  struct ListNode {  

>       int val;  

>       ListNode *next;  

>       ListNode(int x) : val(x), next(NULL) {}  

>   };  

  
 class Solution {
 public:
     ListNode *swapPairs(ListNode *head) {
         if(head ==NULL)
             return NULL;
         ListNode * tmp = head;
         ListNode result(0);
         ListNode * p = &result;
         
         bool isSingle = false;
         while(tmp != NULL)
         {
             ListNode* l1 = tmp;
             if(tmp->next == NULL)
             {
                 isSingle = true;
                 break;
             }
             ListNode* nexttmp = tmp->next->next;
             ListNode* l2 = tmp->next;
             p->next = l2;
             l2->next = l1;
             l1->next = NULL;
             p = l1;
     
             tmp = nexttmp;
         }
         if(isSingle)
             p->next = tmp;
         return result.next;
     }
 };

