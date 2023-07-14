# DDD

* interface : 将协议相关的结构转化为领域内部结构，向App层调用
* app:粘合多个领域
* Domain:功能
* Infrastructure： 基础设施，eg:DB，MQ，Router
# 测试流程
*单元测试app 层的每一个接口都有对应的单元测试和GM测试
要求单元测试覆盖率达60%以上
* 压力测试，采样文件进版本管理
# 交付过程
 * 测试完，发起code review ,review 通过后，合入master分支