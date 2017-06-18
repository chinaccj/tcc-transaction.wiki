# 项目背景
因公司项目做分布式改造，使用的dubbo rpc框架，所以必须解决分布式最终一致性问题。

# 项目特点
本框架特点。本框架的核心思想源自支付宝的tcc框架。以xid（分布式事务id）贯穿整个tcc的try,commit,rollback. 使用这种设计的优点
1. xid由业务自定义生成，可以在xid生成的时候加入业务分库分表的等属性，方便后续业务横向扩展。
2. commit/rollback方法参数非常简单，简单到只需要一个xid参数。考虑到框架未来的扩展性，增加了TccContext作为commit/rollback的第二个参数. 




# 框架使用约定
1.需要分布式事务的地方，在全局方法（调用起点）上加上@TCCTransactional，如果开发不遵守约定，在调用的节点上也加上@TCCTransactional，会导致commit或者rollback重复调用。如果业务接口实现了幂等性，重复执行对业务没有影响。
2.不支持对facade(api) 通过ThreadPool 形式并发调用。因为异步线程无法传递ThreadLocal信息。