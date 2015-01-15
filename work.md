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





# rest
python 日期 时间戳转换
完成了关系网/时间线/河流图的rest接口
添加对tmp关系网的接口和放射图的接口。

django post请求 403错误 解决方法  http://blog.csdn.net/chenlei0630/article/details/42421827

我记住你了！！ 调了一下午啊！！
数据库表插入出错：错误原因：1数据库表设计问题，自增键应该是唯一主键，其他的可能做主键的组合字段可以设为unique。  2数据库表自增值已经达到了最大值上限。  3django 插入数据时的构造函数  直接用默认的 ， 用objects.create()出错。

task表修改，并新建一个任务表
修改配置和获得子专题的rest