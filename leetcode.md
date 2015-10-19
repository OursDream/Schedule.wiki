### Math
**数值计算问题一定要考虑是否超出表示范围。 溢出问题。**

int min = -2147483648;
System.out.println(Math.abs(min));
output:-2147483648

int表示范围的最小值取绝对值还是负数！！记住

另外不能用if(a*b <0) 来判断a，b异号  如果 a =-2147483648 b = -1 a×b 依然小于0 
**要将min先做long转型才可以。**

可以用((dividend^divisor) >> 31) ? (-result) : (result);
判断两个数字是否同号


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


class Solution {
public:
    /**
     * @param s: A string 
     * @param p: A string includes "." and "*"
     * @return: A boolean
     */
    bool isMatch(const char *s, const char *p) {
        // write your code here
        if(*p=='\0') return *s=='\0';
        if(*(p+1)!='*'){
            if(*s!='\0'&&(*p==*s||*p=='.'))
                return isMatch(++s,++p);
            else return false;
        }
        else{
            do{
                if(isMatch(s,p+2))
                    return true;
            }while(*s!='\0'&&(*p==*s||*p=='.')&&s++);
        }
        return false;
    }
};


class Solution {
public:
    /**
     * @param matrix: a matrix of 0 and 1
     * @return: an integer
     */
    int maxBaseSquare(vector<int>& matrix){
        int mx = 0;
        stack<int> stk;
        for(int i=0; i<matrix.size(); i++){
            while(!stk.empty()&&matrix[i]<matrix[stk.top()]){
                int h = matrix[stk.top()];
                stk.pop();
                int wide = i-1-(stk.empty()?-1:stk.top());
                int mn = min(h,wide);
                if(mn*mn>mx)
                    mx = mn*mn;
            }
            stk.push(i);
        }
        return mx;
    }
    int maxSquare(vector<vector<int> > &matrix) {
        // write your code here
        if(matrix.size()==0||matrix[0].size()==0)
            return 0;
        int mx = 0;
        int row = matrix.size();
        int col = matrix[0].size();
        vector<int> base(col+1,0);
        for(int i = 0; i<row; i++){
            for(int j=0; j<col; j++){
                if(matrix[i][j]==0)
                    base[j] = 0;
                else
                    base[j] += 1;
            }
            int temp = maxBaseSquare(base);
            if(temp>mx)
                mx = temp;
        }
        return mx;
    }
};
