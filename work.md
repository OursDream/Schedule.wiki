## 实体关系项目
现在导入的数据的时间区间  1406454420~1410511034 

导出
./mongoexport -h 10.9.0.41:26066 -d tsina -c tsinaMsg -o ../../tsinaMsg.dat -q {"pt":{"$gte":1406454420,"$lte":1410511034}} 

导出数据出错，原因是-q query处 query应加入单引号内，如下：
./mongoexport -h 10.9.0.41:26066 -d tsina -c tsinaMsg -o ../../tsinaMsg.dat -q '{"pt":{"$gte":1406454420,"$lte":1410511034}}' 

导入
./mongodb-linux-x86_64-2.6.6/bin/mongoimport -h 192.168.2.23:27017 -d zx -c weiboMsg 0903.txt

删除collection
db.collection.drop（）;

安装pymongo

安装hadoop
http://hadoop.apache.org/docs/r1.0.4/cn/quickstart.html

改网络图重复节点问题  点id 和边id的问题  
**解决方案**
用实体id和消歧id组合键来作为唯一id，为了防止出现很多该消歧的实体没有消歧成功的情况，如很多习近平消歧id为-1,将那些消歧id为-1的但是同时也有消歧id为其他的，如12,34,55;12,34,55中选择一个出现次数最多的，作为-1的那个实体的消歧id。
整体来说 就是将消歧id为-1的转换为其他值。如果某个名字的实体的消歧id只有-1,则保持不变。

服务日志
请教服务日志如何定位出错位置？

将头文件加入合适的命名空间。 并修改相应的程序。

学习如何解决git的冲突





# rest
python 日期 时间戳转换
完成了关系网/时间线/河流图的rest接口
添加对tmp关系网的接口和放射图的接口。

django post请求 403错误 解决方法  http://blog.csdn.net/chenlei0630/article/details/42421827

我记住你了！！ 调了一下午啊！！
数据库表插入出错：错误原因：1数据库表设计问题，自增键应该是唯一主键，其他的可能做主键的组合字段可以设为unique。  2数据库表自增值已经达到了最大值上限。  3django 插入数据时的构造函数  直接用默认的 ， 用objects.create()出错。

task表修改，并新建一个任务表
修改配置和获得子专题的rest

###首页事件名没出来的问题
是由于rest请求去查库时用的实体类型是"eve"，而库里存储时用到的是“evt”

###首页热点实体查询的query没看懂？

###热点实体没有出来的问题
是由于mongo库和查询的类型不同，ch和type字段在mongo库中是int32而在rest查询时确实以str的形式查询的。

###screen 处于attached无法连接的问题
screen -D  -r ＜session-id>
解释：-D -r 先踢掉前一用户，再登陆。

### mongodb C++ driver wiki
https://github.com/mongodb/mongo-cxx-driver/wiki/Tutorial
