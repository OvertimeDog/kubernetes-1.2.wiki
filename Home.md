# cAdvisor 变更记录，2016-06-07
1. cAdvisor 存储层实现与gse 数据管道对接
2. cAdvisor 将数据写入gse 数据管道的时候增加 容器的信息
3. cAdvisor 发送数据增加设置SetWriteDeadLine 参数，设置为5秒超时。

# cAdvisor 变更记录  2016-07-18
1. cAdvisor 增加API 获取numainfo 信息
2. cAdvisor 合并 社区0.23-master 版本