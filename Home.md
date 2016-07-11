# cAdvisor 变更记录，2016-06-07
1. cAdvisor 存储层实现与gse 数据管道对接
2. cAdvisor 将数据写入gse 数据管道的时候增加 容器的信息
3. cAdvisor 发送数据增加设置SetWriteDeadLine 参数，设置为5秒超时
