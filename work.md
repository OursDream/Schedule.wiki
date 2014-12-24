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


# rest
python 日期 时间戳转换

按关系网读取专题
URL 	http://192.168.2.23:8001/api/topic_network
Test URL 	http://192.168.2.23:8001/api/topic_network?task_id=r5522
Method 	GET
参数 	名称 	类型 	说明
task_id 	string 	专题任务id: rxxxx
返回结果字段 	名称 	类型与范围 	说明
state 	integer 	查询状态  1—成功  0—输入的时间超出专题监控范围 （需要添加个-1 表示net_type 不对）
jsonstr 	string 	前端需要的数据结构的json格式 