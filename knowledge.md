unix path 
consider /../   //   /.../.../ case

## python 
python 判断none

python hashlib.md5;

python 单引号和双引号区别

python is 和==的区别  （小的整数和字符串常量可能会有缓存机制的问题。P164）

python 没有++和--运算符

python 没有 ?: 没有switch语句，没有do... while 语句

python 中not的用法：区分

了解一些常用包  os，sys,random，re(模式匹配)，copy，pickle
了解常用的方法  dir(),exec(),execfile，type()

### 第三章
python中运行系统命令，不能简单的输入命令，有些命令可以用os.system包
复合语句提示符... ， 需要敲两次回车才能运行复合语句。

UNIX可执行脚本(#!)
第一行特定的  #!/usr/bin   #!加python解释器路径。

input()接受合法的python格式  ，如果输入字符串需要加入引号 如‘hello’， input(1+4),得到的是5
raw_input接受输入内容都作为字符串处理，包括数字。

可以通过import来执行程序，但是只有在第一次导入的时候会执行，如果再次导入，将不再执行。这是刻意设计的 ，因为导入操作开销很大。 如果需要再次运行，可以调用imp标准库中的reload.


### 第四章
**字符串 **
**列表 **
具有sort，reverse方法，进行边界检测
Matrix = [[1,2,3],[4,5,6],[7,8,9]]
列表解析 [row[1]+1 for row in matrix]
生成器表达式 G=（sum(row) for row in matrix）
生成器表达式是在python2.4中引入的，当序列过长， 而每次只需要获取一个元素时，应当考虑使用生成器表达式而不是列表解析。生成器表达式的语法和列表解析一样，只不过生成器表达式是被（）括起来的，而不是[]，

**字典**
in关系表达式允许查询字典中的键是否存在。
get方法，带有默认值的条件索引。

**元组**
元组基本上就像一个**不可改变**的列表。
index(),count（）,方法。
他的关键是不可变行。如程序传递集合对象。P109

**文件**
open(),

**集合**
唯一的不可变的对象的无序集合。  可以通过内置函数set创建。
可以做集合的交集，并集。

python中还添加了decimal,分数fractioin

repr , str函数的区别。
可以用连续比较  X<Y<Z

//操作符把结果向下截断。  math.trunc则是直接去掉小数部分。
二/八等转十进制； 十进制转其他  int('',16),也可以用eval。

###第六章 动态类型简介
对象是分配的一块内存
变量是系统表的元素
引用是自动形成的从变量到对象的指针。
**类型属于对象，而不是变量**

**python的对象垃圾回收机制**
L1=[2，3，4]
**L2=L1    此处是共享引用，指向同一个对象**
**L2=L1[:]  此处L2是L1的copy副本。创建了新的对象**


###第七章  字符串
in 可以表示find的概念
ord()字符转ASCII  chr(),ASCII转字符

###第八章  列表与字典
对于字典对象 D，   for key in D:  与 for key in D.keys(): 等价;
dict.fromkeys([],0)  一种字典初始化方法

###第九章 元组文件及其他
x=（40）  an integer
x=(40,)   an tuple
pickle 模块 对象序列化模块

##c++
map中value的更新：直接插入带新value的pair是不能成功的。而且像这种std::map<std::string,int> temp = iter_ERM->second; 是传值的，对temp的修改不能更改到iter_ERM迭代器。 而java是可以的，java是传引用的。
