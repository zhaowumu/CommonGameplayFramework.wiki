关于Experience。官方的描述是这样的：
> Experience是使用 LyraExperienceDefinition 类进行定义的。<br>
位置在 工具栏（Toolbar） > 窗口（Window） > 世界设置（World Settings） > 游戏模式（Game Mode） 下.<br>
可以在World Settings中访问 Default GameplayExperience 。<br>
**你可以将Experience视为Game Mode的高级版本**。在插件中可以存在多种Experience，<br>
它们从同一个父类（B_LyraShooterGameVase ，这是LyraExperienceDefinition的子类）继承而来。

这些自己实现的Experience类其实包含非常多的额外信息，比如：地图，UI，玩家输入，角色技能以及一些游戏规则等自定义的配置。 LyraExperienceDefinition本身继承自 UPrimaryDataAsset（[【UE4 C++】 UDataAsset、UPrimaryDataAsset 的简单使用 - 砥才人 - 博客园](https://link.zhihu.com/?target=https%3A//www.cnblogs.com/shiroe/p/14770421.html)）,也就是说它其实就是一种UE用到的数据配置的封装。其自身实现的逻辑并不多，主要定义了自身的PawnData，定义和管理了自身所使用的GameFeature和一些GameFeatureAction。
![b5e0bd2aa53f2739a764a8aa955048ad_v2-184dd487350e81577ae19139b8552607_1440w](https://github.com/user-attachments/assets/72a46928-e886-4afd-b97e-7a0b57b49a3b)
当然还可以通过继承的方式来修改不同Experience所引用的资源和逻辑。下面是Lyra定义的多种玩法的Experience。
![e87eb785318e9ebdb85b9ab7678b8a1e_v2-e94bd30f4482cee618daed8f3def6309_1440w](https://github.com/user-attachments/assets/ac87b04b-dc2e-4b3e-b5c7-91ea6dcfd34e)

总结来说，Experience算是GameMode的补充版本，它定义了更为高级的游戏规则和资源配置。但是它又不是完全放在服务器上的，它可以通过GameState的方式将数据同步至客户端。
