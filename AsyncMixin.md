# 异步加载
FAsyncMixin 是一个用于简化异步加载管理的混合类（Mixin），它可以帮助开发者更轻松地处理异步加载请求，确保请求的线性处理顺序，并简化代码编写。以下是对这个类的详细注释和讲解：

1. 类的作用
FAsyncMixin 的主要作用是管理异步加载请求，确保这些请求按顺序执行，并在所有加载完成后调用相应的回调函数。它特别适用于需要加载多个资源的场景，比如在游戏开发中加载纹理、模型、声音等资源。

2. 核心功能
异步加载管理：FAsyncMixin 提供了多个 AsyncLoad 方法，用于异步加载不同类型的资源（如 TSoftClassPtr、TSoftObjectPtr、FSoftObjectPath 等），并在加载完成后调用指定的回调函数。

顺序执行：所有异步加载请求会按照它们被调用的顺序依次执行，即使某些资源已经加载完成，也会确保回调函数按顺序调用。

加载完成通知：当所有异步加载请求完成后，OnFinishedLoading 方法会被调用，开发者可以在这里处理加载完成后的逻辑。

取消加载：可以通过 CancelAsyncLoading 方法取消所有正在进行的异步加载请求。



# AsyncMixin 插件迁移及使用指南

Epic 官方的 Lyra 样板项目中包含一个 **AsyncMixin** 插件，用于简化异步加载（如 `TSoftObjectPtr` 资源）的操作。要在自定义的 UE5 项目中使用该插件，可参考以下步骤：

- **迁移插件文件**：首先从 Lyra 源码（可通过 GitHub 获取或从 Marketplace 下载 Lyra 示例）中，找到 `Lyra/Plugins/AsyncMixin` 目录。将整个 **AsyncMixin** 文件夹复制到你自己项目的 `Plugins` 目录（如果没有该目录请自行创建）。然后重新生成项目文件并编译工程，确保插件源码被正确编译进项目 ([[Common User Plugin in Unreal Engine for Lyra Sample Game | Unreal Engine 5.5 Documentation | Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/common-user-plugin-in-unreal-engine-for-lyra-sample-game#:~:text=2.%20Navigate%20to%20the%20,into%20your%20game%20project%27s%20folder)](https://dev.epicgames.com/documentation/en-us/unreal-engine/common-user-plugin-in-unreal-engine-for-lyra-sample-game#:~:text=2.%20Navigate%20to%20the%20,into%20your%20game%20project%27s%20folder))。  
- **启用插件**：在 Unreal 编辑器中，依次打开 **Edit → Plugins**，搜索 “AsyncMixin” 并勾选启用该插件。根据插件定义，`AsyncMixin.uplugin` 的 `"EnabledByDefault": false`，因此需要手动启用。启用后记得保存并重启编辑器，使插件生效 ([[Common User Plugin in Unreal Engine for Lyra Sample Game | Unreal Engine 5.5 Documentation | Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/common-user-plugin-in-unreal-engine-for-lyra-sample-game#:~:text=2.%20Navigate%20to%20the%20,into%20your%20game%20project%27s%20folder)](https://dev.epicgames.com/documentation/en-us/unreal-engine/common-user-plugin-in-unreal-engine-for-lyra-sample-game#:~:text=2.%20Navigate%20to%20the%20,into%20your%20game%20project%27s%20folder))。  
- **添加模块依赖（可选）**：如果在 C++ 模块（`.Build.cs`）中使用 AsyncMixin 的类，需要在模块的 `Public/PrivateDependencyModuleNames` 中加入 `AsyncMixin`。例如参考社区讨论，将 `"AsyncMixin"` 加入 PrivateDependency 列表 ([[ALS and Game features - Pipeline & Plugins - Epic Developer Community Forums](https://forums.unrealengine.com/t/als-and-game-features/1208540#:~:text=%E2%80%9CDataRegistry%E2%80%9D%2C%20%E2%80%9CAsyncMixin%E2%80%9D%2C%20%E2%80%9CEnhancedInput%E2%80%9D%2C%20%E2%80%9CGameSubtitles%E2%80%9D%2C%20%E2%80%9CDeveloperSettings%E2%80%9D%2C,%E2%80%9CAIModule%E2%80%9D)](https://forums.unrealengine.com/t/als-and-game-features/1208540#:~:text=%E2%80%9CDataRegistry%E2%80%9D%2C%20%E2%80%9CAsyncMixin%E2%80%9D%2C%20%E2%80%9CEnhancedInput%E2%80%9D%2C%20%E2%80%9CGameSubtitles%E2%80%9D%2C%20%E2%80%9CDeveloperSettings%E2%80%9D%2C,%E2%80%9CAIModule%E2%80%9D))。这样在编译时才能正确链接 AsyncMixin 模块。

## 异步加载示例与最佳实践

使用 AsyncMixin 的步骤通常如下：在你的类中 **继承** 自 `FAsyncMixin`（该类可在任意 C++ 类（包括 `UObject`）中混入）。然后在需要异步加载资源的地方调用其方法。例如：  
```cpp
class UMyActorComponent : public UActorComponent, public FAsyncMixin
{
    // ... 

    void LoadAsyncExample(const TSoftObjectPtr<UStaticMesh>& MeshPtr)
    {
        // 取消之前的加载请求，防止残留
        CancelAsyncLoading();
        // 发起异步加载：指定资源和完成时的回调
        AsyncLoad(MeshPtr,
            FSimpleDelegate::CreateLambda([this](UStaticMesh* Mesh) {
                // 加载完成后的处理（在主线程回调）
                if (Mesh) { SetStaticMesh(Mesh); }
            })
        );
        // 开始执行异步加载
        StartAsyncLoading();
    }
};
```  
上述代码中，调用顺序很重要：**先** `CancelAsyncLoading()` 清除旧任务，**再** 对每个资源调用 `AsyncLoad(...)` 注册加载请求及回调，最后调用 `StartAsyncLoading()` 启动真正的异步加载 ([[AsyncMixin/Source/Public/AsyncMixin.h at master · kovanci/AsyncMixin · GitHub](https://github.com/kovanci/AsyncMixin/blob/master/Source/Public/AsyncMixin.h#:~:text=,you%20had%20pending%20doesn%27t%20complete)](https://github.com/kovanci/AsyncMixin/blob/master/Source/Public/AsyncMixin.h#:~:text=,you%20had%20pending%20doesn%27t%20complete))。如果忘记调用 `StartAsyncLoading()`，AsyncMixin 会在下一帧自动启动，但为避免一帧的加载闪烁，建议明确调用。  

FAsyncMixin 的回调机制会在所有加载完成后依次执行用户注册的回调函数（即使某些资源已缓冲）。完成后还会调用虚拟函数 `OnFinishedLoading()`（可在派生类中重写，以在全部完成时执行额外逻辑） ([[AsyncMixin/Source/Public/AsyncMixin.h at master · kovanci/AsyncMixin · GitHub](https://github.com/kovanci/AsyncMixin/blob/master/Source/Public/AsyncMixin.h#:~:text=)](https://github.com/kovanci/AsyncMixin/blob/master/Source/Public/AsyncMixin.h#:~:text=))。此外，由于 AsyncMixin 内部会在对象销毁或取消加载时自动解除所有回调绑定，可以 **安全地在 Lambda 中捕获 `this` 指针** ([[AsyncMixin/Source/Public/AsyncMixin.h at master · kovanci/AsyncMixin · GitHub](https://github.com/kovanci/AsyncMixin/blob/master/Source/Public/AsyncMixin.h#:~:text=,that%20none%20of%20the%20callbacks)](https://github.com/kovanci/AsyncMixin/blob/master/Source/Public/AsyncMixin.h#:~:text=,that%20none%20of%20the%20callbacks)) ([[AsyncMixin/Source/Public/AsyncMixin.h at master · kovanci/AsyncMixin · GitHub](https://github.com/kovanci/AsyncMixin/blob/master/Source/Public/AsyncMixin.h#:~:text=)](https://github.com/kovanci/AsyncMixin/blob/master/Source/Public/AsyncMixin.h#:~:text=))。这种设计避免了回调在宿主对象销毁后依然尝试访问已无效对象的问题。  

## 注意事项与常见问题

- **依赖模块**：确保你的项目编译时包含 `Core、CoreUObject、Engine` 等基础模块；在使用 AsyncMixin 时，同样要在项目模块里加上对 `AsyncMixin` 的依赖引用 ([[ALS and Game features - Pipeline & Plugins - Epic Developer Community Forums](https://forums.unrealengine.com/t/als-and-game-features/1208540#:~:text=%E2%80%9CDataRegistry%E2%80%9D%2C%20%E2%80%9CAsyncMixin%E2%80%9D%2C%20%E2%80%9CEnhancedInput%E2%80%9D%2C%20%E2%80%9CGameSubtitles%E2%80%9D%2C%20%E2%80%9CDeveloperSettings%E2%80%9D%2C,%E2%80%9CAIModule%E2%80%9D)](https://forums.unrealengine.com/t/als-and-game-features/1208540#:~:text=%E2%80%9CDataRegistry%E2%80%9D%2C%20%E2%80%9CAsyncMixin%E2%80%9D%2C%20%E2%80%9CEnhancedInput%E2%80%9D%2C%20%E2%80%9CGameSubtitles%E2%80%9D%2C%20%E2%80%9CDeveloperSettings%E2%80%9D%2C,%E2%80%9CAIModule%E2%80%9D))。如果编译时报找不到符号，可检查 Build.cs 配置是否正确。  
- **Blueprint 支持**：AsyncMixin 本身为纯 C++ 插件（无自带蓝图节点）。如果项目是纯蓝图项目，需要先启用 C++ 支持才能使用该插件；在蓝图中可调用引擎提供的 `AsyncLoadAsset` 等节点，但功能与 AsyncMixin 略有不同。  
- **垃圾回收注意**：被异步加载的资源若以指针形式持有，应使用 `UPROPERTY()` 等机制防止被垃圾回收回收，或在回调中对指针进行有效性检查。AsyncMixin 本身会管理加载句柄的生命周期，但不会自动为你的 UPROPERTY 添加引用。  
- **插件版本匹配**：使用时请确保 AsyncMixin 插件版本与当前 UE5 版本匹配（Epic 会在每个 UE 发行版中同步更新 Lyra 中的插件）。若 Engine 版本较新，可从对应版本的 Lyra 仓库获取最新 AsyncMixin 源码。  
- **日志调试**：如果发现加载逻辑有问题，可以在启动命令行中添加 `-LogCmds="LogAsyncMixin Verbose"` 以查看详细日志。这能帮助诊断加载是否正常触发和完成。  
- **Cancellation 使用**：每次发起新加载前**务必**先调用 `CancelAsyncLoading()` ([[AsyncMixin/Source/Public/AsyncMixin.h at master · kovanci/AsyncMixin · GitHub](https://github.com/kovanci/AsyncMixin/blob/master/Source/Public/AsyncMixin.h#:~:text=,you%20had%20pending%20doesn%27t%20complete)](https://github.com/kovanci/AsyncMixin/blob/master/Source/Public/AsyncMixin.h#:~:text=,you%20had%20pending%20doesn%27t%20complete))。这可避免重用对象时触发旧的回调，或在需要替换加载任务时造成冲突。

通过上述步骤，即可在自己的 UE5 官方版项目中移植并启用 Lyra 示例的 AsyncMixin 插件，从而方便地进行异步资源加载开发 ([[Common User Plugin in Unreal Engine for Lyra Sample Game | Unreal Engine 5.5 Documentation | Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/common-user-plugin-in-unreal-engine-for-lyra-sample-game#:~:text=2.%20Navigate%20to%20the%20,into%20your%20game%20project%27s%20folder)](https://dev.epicgames.com/documentation/en-us/unreal-engine/common-user-plugin-in-unreal-engine-for-lyra-sample-game#:~:text=2.%20Navigate%20to%20the%20,into%20your%20game%20project%27s%20folder)) ([[AsyncMixin/Source/Public/AsyncMixin.h at master · kovanci/AsyncMixin · GitHub](https://github.com/kovanci/AsyncMixin/blob/master/Source/Public/AsyncMixin.h#:~:text=,you%20had%20pending%20doesn%27t%20complete)](https://github.com/kovanci/AsyncMixin/blob/master/Source/Public/AsyncMixin.h#:~:text=,you%20had%20pending%20doesn%27t%20complete))。

**参考资料：** Epic 官方 Lyra 示例（GitHub）、开发者论坛和源码注释 ([[Common User Plugin in Unreal Engine for Lyra Sample Game | Unreal Engine 5.5 Documentation | Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/common-user-plugin-in-unreal-engine-for-lyra-sample-game#:~:text=2.%20Navigate%20to%20the%20,into%20your%20game%20project%27s%20folder)](https://dev.epicgames.com/documentation/en-us/unreal-engine/common-user-plugin-in-unreal-engine-for-lyra-sample-game#:~:text=2.%20Navigate%20to%20the%20,into%20your%20game%20project%27s%20folder)) ([[ALS and Game features - Pipeline & Plugins - Epic Developer Community Forums](https://forums.unrealengine.com/t/als-and-game-features/1208540#:~:text=%E2%80%9CDataRegistry%E2%80%9D%2C%20%E2%80%9CAsyncMixin%E2%80%9D%2C%20%E2%80%9CEnhancedInput%E2%80%9D%2C%20%E2%80%9CGameSubtitles%E2%80%9D%2C%20%E2%80%9CDeveloperSettings%E2%80%9D%2C,%E2%80%9CAIModule%E2%80%9D)](https://forums.unrealengine.com/t/als-and-game-features/1208540#:~:text=%E2%80%9CDataRegistry%E2%80%9D%2C%20%E2%80%9CAsyncMixin%E2%80%9D%2C%20%E2%80%9CEnhancedInput%E2%80%9D%2C%20%E2%80%9CGameSubtitles%E2%80%9D%2C%20%E2%80%9CDeveloperSettings%E2%80%9D%2C,%E2%80%9CAIModule%E2%80%9D)) ([[AsyncMixin/Source/Public/AsyncMixin.h at master · kovanci/AsyncMixin · GitHub](https://github.com/kovanci/AsyncMixin/blob/master/Source/Public/AsyncMixin.h#:~:text=,you%20had%20pending%20doesn%27t%20complete)](https://github.com/kovanci/AsyncMixin/blob/master/Source/Public/AsyncMixin.h#:~:text=,you%20had%20pending%20doesn%27t%20complete)) ([[AsyncMixin/Source/Public/AsyncMixin.h at master · kovanci/AsyncMixin · GitHub](https://github.com/kovanci/AsyncMixin/blob/master/Source/Public/AsyncMixin.h#:~:text=,that%20none%20of%20the%20callbacks)](https://github.com/kovanci/AsyncMixin/blob/master/Source/Public/AsyncMixin.h#:~:text=,that%20none%20of%20the%20callbacks)) ([[AsyncMixin/Source/Public/AsyncMixin.h at master · kovanci/AsyncMixin · GitHub](https://github.com/kovanci/AsyncMixin/blob/master/Source/Public/AsyncMixin.h#:~:text=)](https://github.com/kovanci/AsyncMixin/blob/master/Source/Public/AsyncMixin.h#:~:text=))。

条件加载：可以通过 AsyncCondition 方法添加一个条件，只有当条件满足时才会继续执行后续的加载请求。

3. 使用方法
继承：首先，你需要让你的类继承自 FAsyncMixin。即使你的类已经是 UObject，也可以同时继承 FAsyncMixin。

异步加载：在你的类中，你可以通过调用 AsyncLoad 方法来发起异步加载请求。你可以为每个加载请求指定一个回调函数，当资源加载完成后，回调函数会被调用。

启动加载：在发起所有加载请求后，调用 StartAsyncLoading 方法来启动异步加载过程。如果你忘记调用这个方法，FAsyncMixin 会在下一帧自动调用它。

取消加载：如果你需要取消所有正在进行的加载请求，可以调用 CancelAsyncLoading 方法。

```
class MyClass : public UObject, public FAsyncMixin
{

    public:
    void LoadResources()
    {
        // 取消之前的加载请求
        CancelAsyncLoading();

        // 发起异步加载请求
        AsyncLoad(SoftObjectPath1, [this]() {
            // 资源1加载完成后的处理
        });

        AsyncLoad(SoftObjectPath2, [this]() {
            // 资源2加载完成后的处理
        });

        // 启动异步加载
        StartAsyncLoading();
    }

protected:
    virtual void OnFinishedLoading() override
    {
        // 所有资源加载完成后的处理
    }
};
```
5. 内部实现
FLoadingState：FAsyncMixin 内部使用 FLoadingState 类来管理异步加载的状态。FLoadingState 是一个共享的、动态创建的对象，它负责存储所有的加载请求和回调函数。FAsyncMixin 本身不持有任何内存，所有的状态都存储在 FLoadingState 中。

FAsyncStep：FLoadingState 内部使用 FAsyncStep 来表示一个异步加载步骤。每个步骤包含一个回调函数和一个可选的 FStreamableHandle 或 FAsyncCondition，用于管理加载过程。

6. FAsyncCondition
FAsyncCondition 是一个用于在异步加载过程中添加自定义条件的类。它允许你在加载过程中暂停，直到某个条件满足后再继续执行后续的加载请求。

7. FAsyncScope
FAsyncScope 是一个独立的异步加载管理器，适用于那些不适合使用 FAsyncMixin 的场景。它提供了与 FAsyncMixin 相同的功能，但可以独立使用，而不需要继承。

8. 总结
FAsyncMixin 是一个强大的工具，特别适合需要管理多个异步加载请求的场景。它简化了异步加载的管理，确保加载请求按顺序执行，并提供了丰富的回调机制来处理加载完成后的逻辑。通过继承 FAsyncMixin，你可以轻松地在你的类中实现复杂的异步加载逻辑。