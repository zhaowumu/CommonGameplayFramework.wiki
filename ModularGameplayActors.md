# Modular来隔离引擎和项目层

就是对所有涉及到的引擎原有模块做出继承
也就是充当了项目和引擎之间的缓冲带。
目的是让任意一方的改动都不至于影响另外一方，既带来项目的自由度，又能便捷的做引擎维护和升级。
提供了一些供项目继承的基类。

在编写这些C++ Actor的时候，每个新的Actor类，都得在BeginPlay和EndPlay调用AddReceiver和RemoveReceiver，还是挺麻烦的。

![993a0259e2150b4126657d392557e25c_v2-d380d507c096b8b2ce14ab63c330f442_1440w](https://github.com/user-attachments/assets/157d1683-bbb2-4611-bf65-f4a75563fb40)

定义在ModularGameplayActors文件夹内。子类比较多，分别对应gameplay中的各个类型。实现的逻辑不多，主要有几个函数，<br>
通过**UGameFrameworkComponentManager**添加、释放组件，以及触发指定事件。

重载的逻辑主要有两部分，一是把自己注册给GFCM，二是把自己的一些有用的事件转发给GameFeature的Component，比如截图上的ReceivedPlayer和PlayerTick。

![1acdbeef3eb0dbdf4b9ed4199e27d089_v2-1ef436d2d708c8933ad5508aa96fd6e2_1440w](https://github.com/user-attachments/assets/7f10adcf-25df-45de-b38a-41816d62e305)

几个关键函数

PreInitializeComponents，将自身注册给mgr，并自动实例化配置的组件。
BeginPlay，触发事件，参数是字符串"GameActorReady"。
EndPlay，释放组件。
actor在这一层的作用，只是定义基类，实现基础逻辑，管理对应功能组件的生命周期，游戏相关的逻辑还要在子类自己实现。