# 异步加载
FAsyncMixin 是一个用于简化异步加载管理的混合类（Mixin），它可以帮助开发者更轻松地处理异步加载请求，确保请求的线性处理顺序，并简化代码编写。以下是对这个类的详细注释和讲解：

1. 类的作用
FAsyncMixin 的主要作用是管理异步加载请求，确保这些请求按顺序执行，并在所有加载完成后调用相应的回调函数。它特别适用于需要加载多个资源的场景，比如在游戏开发中加载纹理、模型、声音等资源。

2. 核心功能
异步加载管理：FAsyncMixin 提供了多个 AsyncLoad 方法，用于异步加载不同类型的资源（如 TSoftClassPtr、TSoftObjectPtr、FSoftObjectPath 等），并在加载完成后调用指定的回调函数。

顺序执行：所有异步加载请求会按照它们被调用的顺序依次执行，即使某些资源已经加载完成，也会确保回调函数按顺序调用。

加载完成通知：当所有异步加载请求完成后，OnFinishedLoading 方法会被调用，开发者可以在这里处理加载完成后的逻辑。

取消加载：可以通过 CancelAsyncLoading 方法取消所有正在进行的异步加载请求。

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