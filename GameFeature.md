关于GF的规则我还是推荐去看大钊的系列：[《InsideUE5》GameFeatures架构（一）发展由来](https://zhuanlan.zhihu.com/p/467236675)。我对这个架构的理解就是传统游戏中DLC的概念。
通过提前设计模块化的功能来完成功能的动态扩展。拿我比较喜欢玩的一个系列：全面战争来说，每一作都会有一个叫做血腥包的DLC，如果你购买了血包，那么在战斗中你会看到满屏的血液特效和残肢断臂。
![d0156c9c319733b1ebcd26955d69cd8d_v2-0ba22f8dc0600fb93d091ae0e87b3b2e_1440w](https://github.com/user-attachments/assets/b5f6ae1a-e242-416c-87d6-e745809705e8)

GameFeature的4个状态：
State|说明
---|:--:
Installed|插件在本地存储中（即在硬盘驱动器上），但他尚未注册、加载、激活（在Content中不显示）
Registered|插件中的资产为已知，但尚未被加载，除了处于发现的原因之外（它尚未对游戏产生影响）
Loaded|插件被加载到内存中，并在某些游戏系统中注册，但尚未激活，不影响Gameplay
Active|插件已加载并完全激活，正在对游戏产生影响

* GF激活的时候，会执行Action::OnGameFeatureActivating()；
* GF取消激活的时候，执行Action:: OnGameFeatureDeactivating()。

因此一个GFA典型的动作发生在OnGameFeatureActivating和OnGameFeatureDeactivating这两个回调上，正如BeginPlay和EndPlay相对于Actor的作用一样。