# UGameFrameworkComponent
我们看到了epic分别对常用的几个类添加了一个新的Component

组件基类UGameFrameworkComponent，继承UActorComponent。可以看到基类并没有提供多少方法，只是几个简单的get接口，加上迭代器支持。

提供了几个默认的子类，包括Controller、GameState、Pawn、PlayerState，可以看出这几个类型，并不是新加的，而是对应gameplay框架的其他类。这样做的结果，是将actor的组件，分成了两类。
* 一类直接继承UActorComponent（引擎相关功能，动画、scene等），
* 一类继承UGameFrameworkComponent（支持自动添加，将游戏逻辑分解）。

目前来看，将组件分两个类型，支持将游戏逻辑分解到组件中，是单独增加组件层的主要作用，可以降低游戏逻辑复杂度。

在游戏逻辑上，以controller为例，就是把之前controller的逻辑，分解到不同的UControllerComponent去实现。AModularPlayerController调用多个逻辑粒度更小的controller组件，这样更符合单一职责，也容易复用一些逻辑。

PlayerState Pawn GameState Controller

而且都是继承自 **UGameFrameworkComponent**

那么我们先来看看UGameFrameworkComponent 有啥特殊的地方，

结果是没啥特别，就给了三个函数
![image](https://github.com/user-attachments/assets/44a67f78-e1dd-4a71-a7d5-fa4e986c4aef)

# UGameFrameworkComponentManager

继承自USubsystem的子类UGameInstanceSubsystem。

两个主要功能，一是管理数据，二是提供接口，由外部调用，起逻辑解耦的作用。

管理数据，包含两部分：
* 一是记录actor对应的组件
* 二是记录actor绑定了哪些委托

记录了数据，自然实现的逻辑也和数据相关，也是两部分，一是自动给actor添加注册好的组件，二是触发actor绑定的委托。使用时会结合其他系统，在下边会提到。