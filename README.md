# Optimization-Steps
优化步骤

优化理论入门
(1)优化7步
1.measure：
2.measure
3.measure(optional)
4.attempt to fix
5.measure
6.measure
7.measure(optional)
(2)主要性能问题
1.堆分配（调用new)
libararies也会分配
2.低效的数据结构
频繁遍历大型数组
有大量的字符串比较或哈希操作
3.CPU缓存利用率
CPU喜欢连续的内存空间
4.减少N
把数组分成active和inactive2个
5.时间分隔
如果时间间隔过长，跳出循环
6.空间分隔
7.减少内存分配
使用分配器
使用静态分配的数据结构
对象池