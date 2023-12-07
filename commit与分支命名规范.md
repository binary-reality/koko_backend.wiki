分支命名：

使用([分支类型]_[函数名])进行命名。

分支类型如下：

* feature：新功能
* bugfix：bug修复
* rewrite：重构
* test：测试

commit进行提交时遵循以下命名规范：

[分支名]_[commit状态]

commit状态指当前commit结束后代码所处状态，包括：

* unfinished：尚未完成，主体功能仍有欠缺
* uncomfirmed：代码基本实现，正确性尚未验证
* untested：正确性部分验证，测试尚未实现
* tested：进行了部分测试且正确
* unfixed：bug尚未修复
* fixed：进行测试，原先已经修复
* backed：发生了回退情况

其中，前4中状态针对功能开发与重构，后三种针对bug修复。

提交说明依然会根据情况进行修改。

还请大家按说明提交（可能会比较繁琐）