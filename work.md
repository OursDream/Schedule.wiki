## 实体关系项目
现在导入的数据的时间区间  1406454420~1410511034 


./mongoexport -h 10.9.0.41:26066 -d tsina -c tsinaMsg -o ../../tsinaMsg.dat -q {"pt":{"$gte":1406454420,"$lte":1410511034}} 

导出数据出错，原因是-q query处 query应加入单引号内，如下：
./mongoexport -h 10.9.0.41:26066 -d tsina -c tsinaMsg -o ../../tsinaMsg.dat -q '{"pt":{"$gte":1406454420,"$lte":1410511034}}' 

导出数据2013.9.12-2014.9.12
./mongoexport -h 10.9.0.41:26066 -d tsina -c tsinaMsg -o ../../tsinaMsg.dat -q '{"pt":{"$gte":1378915200,"$lte":1410511034}}'
共14489426条  11G