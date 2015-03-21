### Math
**数值计算问题一定要考虑是否超出表示范围。 溢出问题。**

int min = -2147483648;
System.out.println(Math.abs(min));
output:-2147483648

int表示范围的最小值取绝对值还是负数！！记住

另外不能用if(a*b <0) 来判断a，b异号  如果 a =-2147483648 b = -1 a×b 依然小于0 
**要将min先做long转型才可以。**


int L=1; int num=1; string str ="a";
if(L-num >=str.size()) 结果总是ture; why??
string::size（） 返回值为size_t,
**typedef unsigned int size_t**
**size_t是无符号,int是有符号的。**


## python
>             if myset:
>                 ans+=[[num[0]]+lis for lis in myset]
>             else:
>                 ans+=[[num[0]]]
python 中如果myset为空ans+=[[num[0]]+lis for lis in myset] 语句执行结果为空


**python 中切片是浅拷贝。。。 常常会引起错误，  注意！！**

**result=[ts+ip for ip in temp]  如果temp为[]  则result也为[]**

python 除法 3/-10 竟然得-1  天哪！！ 不是地板除啊。

##动态规划
* 凡是可以用递归的都要考虑是否可以用动态规划

##递归

## 二叉树
**在求路径相关的题目时，注意当左子树或右子树为none时，只有一条路径可选**

##回溯