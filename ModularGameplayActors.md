# Modular来隔离引擎和项目层

就是对所有涉及到的引擎原有模块做出继承
也就是充当了项目和引擎之间的缓冲带。
目的是让任意一方的改动都不至于影响另外一方，既带来项目的自由度，又能便捷的做引擎维护和升级。
提供了一些供项目继承的基类。

在编写这些C++ Actor的时候，每个新的Actor类，都得在BeginPlay和EndPlay调用AddReceiver和RemoveReceiver，还是挺麻烦的。

定义在ModularGameplayActors文件夹内。子类比较多，分别对应gameplay中的各个类型。实现的逻辑不多，主要有几个函数，<br>
通过**UGameFrameworkComponentManager**添加、释放组件，以及触发指定事件。

几个关键函数

PreInitializeComponents，将自身注册给mgr，并自动实例化配置的组件。
BeginPlay，触发事件，参数是字符串"GameActorReady"。
EndPlay，释放组件。
actor在这一层的作用，只是定义基类，实现基础逻辑，管理对应功能组件的生命周期，游戏相关的逻辑还要在子类自己实现。