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

好的，我会为你提炼 AsyncMixin 的 API 注释（无需解释内部原理），并结合源码写出多种实战代码片段，包括：加载单个资源、多个资源、使用条件和事件等典型场景。整理好后尽快反馈给你。

# AsyncMixin 插件使用指南

## 公共 API 简介

- **AsyncLoad**：异步加载一个资源（可传入 `TSoftObjectPtr`、`TSoftClassPtr` 或 `FSoftObjectPath` 等）。资源加载完成后自动调用提供的回调函数。如果传入的是资源路径数组，则会等待所有资源加载完成后再调用回调。  
- **AsyncPreloadPrimaryAssetsAndBundles**：异步加载指定主数据资产列表（`PrimaryAssetId`）及其对应的资源包（Bundle）。加载完成后触发回调。  
- **AsyncCondition**：在异步加载流程中插入一个自定义条件，只有当条件返回 `EAsyncConditionResult::Complete` 时，才继续执行后续加载步骤。可用于等待某个状态或条件满足后再继续后续逻辑。  
- **AsyncEvent**：在异步加载步骤中插入一个无资源绑定的回调函数。当异步加载流程运行到该步骤时执行回调。常用于不依赖资源加载结果的逻辑点（例如插入延迟操作或播放动画）。  
- **StartAsyncLoading**：启动所有之前注册的异步加载请求，并开始执行回调序列。在调用完 `AsyncLoad/AsyncEvent/AsyncCondition` 等后需调用此函数开始实际加载；如果忘记调用，框架会在下一帧自动启动一次。  
- **CancelAsyncLoading**：取消所有挂起的异步加载请求。通常在重新配置要加载的内容前调用，以清除之前未完成的加载操作。  
- **IsAsyncLoadingInProgress**：检查是否还有异步加载正在进行。返回 `true` 表示当前仍有资源未加载完成或回调未执行。  
- **OnStartedLoading/OnFinishedLoading**：可在派生类中重写，用于在异步加载序列开始和全部完成时执行自定义逻辑。  

这些 API 都属于 `FAsyncMixin` 类。如果要在自己类中使用，需让类继承自 `FAsyncMixin`（同时仍可继承自 `UObject` 或组件类等）。例如：  
```cpp
class UMyComponent : public UActorComponent, public FAsyncMixin { /* ... */ };
```

## 示例代码

1. **加载单个资源并设置组件**：取消之前的加载请求，使用 `AsyncLoad` 异步加载一个 `TSoftObjectPtr` 资源。加载完成后在回调中将其设置到组件上，然后调用 `StartAsyncLoading()` 开始执行加载。  
   ```cpp
   void UMyComponent::LoadMesh(const TSoftObjectPtr<UStaticMesh>& MeshAsset)
   {
       CancelAsyncLoading();  // 取消之前的挂起加载
       // 异步加载资源，完成后设置到组件
       AsyncLoad(MeshAsset, [this](UStaticMesh* LoadedMesh) {
           if (LoadedMesh)
           {
               SetStaticMesh(LoadedMesh);
           }
       });
       StartAsyncLoading();  // 启动异步加载流程
   }
   ```
   
2. **加载多个资源并统一回调**：同时加载多个资源，并在所有资源都加载完成后执行统一回调。这里将多个 `TSoftObjectPtr` 转换为 `FSoftObjectPath` 数组，再调用 `AsyncLoad`。  
   ```cpp
   void UMyComponent::LoadMultipleAssets(const TSoftObjectPtr<UTexture2D>& TexA, const TSoftObjectPtr<UMaterial>& MatB)
   {
       CancelAsyncLoading();  // 取消之前的加载
       // 构建资源路径数组
       TArray<FSoftObjectPath> ToLoad;
       ToLoad.Add(TexA.ToSoftObjectPath());
       ToLoad.Add(MatB.ToSoftObjectPath());
       // 异步加载多个资源，全部完成后执行回调
       AsyncLoad(ToLoad, [this]() {
           // 所有资源加载完成后的统一逻辑
           // 例如：检查资源并设置到相关组件
           // 注意：可以通过原先的 TSoftObjectPtr 调用 Get() 访问加载的 UObject*
       });
       StartAsyncLoading();  // 启动加载
   }
   ```

3. **在回调中使用 `this` 指针（安全示例）**：在 Lambda 回调中捕获 `this` 是安全的，因为 `FAsyncMixin` 会在对象销毁或调用 `CancelAsyncLoading()` 时自动解除回调绑定。例如：  
   ```cpp
   void UMyComponent::LoadData(const TSoftObjectPtr<UMyDataAsset>& DataAsset)
   {
       CancelAsyncLoading(); 
       AsyncLoad(DataAsset, [this](UMyDataAsset* Data) {
           // 这里可以直接使用 this 指针，安全性由 AsyncMixin 管理
           if (Data)
           {
               UseData(Data);  // 假设这是组件的自定义方法
           }
       });
       StartAsyncLoading();
   }
   ```
   *解释：上例中 Lambda 捕获了 `this` 指针。由于 `FAsyncMixin` 会跟踪所有回调，当对象被销毁或取消加载时，它会自动移除尚未执行的回调，从而避免回调执行时 `this` 失效的问题*。

4. **使用 `AsyncEvent` 插入回调**：在异步加载的序列中插入一个不依赖资源的自定义回调。下例中在两个资源加载步骤之间插入一个额外回调点。  
   ```cpp
   void UMyComponent::LoadAssetsWithEvent(const TSoftObjectPtr<UTexture2D>& Tex, const TSoftObjectPtr<USoundBase>& Snd)
   {
       CancelAsyncLoading();
       // 第一个资源异步加载
       AsyncLoad(Tex, [this](UTexture2D* LoadedTex) {
           // 设置纹理等操作
       });
       // 插入一个中间回调（无资源）
       AsyncEvent([this]() {
           // 资源A 加载后，在此执行额外逻辑（例如 UI 更新或播放动画）
       });
       // 第二个资源异步加载
       AsyncLoad(Snd, [this](USoundBase* LoadedSnd) {
           // 设置声音等操作
       });
       StartAsyncLoading();
   }
   ```
   *解释：`AsyncEvent` 会在当前加载步骤完成后调用指定的 Lambda。它不绑定任何资源，仅插入一个回调，使开发者可以在加载流程中增加自定义逻辑。*

5. **使用 `AsyncCondition` 等待条件成立后再继续加载**：插入一个自定义条件检查点，只有条件返回完成后才会继续后续回调。下例中使用 `EAsyncConditionResult` 来判断条件：  
   ```cpp
   void UMyComponent::LoadAfterCondition()
   {
       CancelAsyncLoading();
       // 添加自定义条件（假设 CheckSomething() 每帧更新）
       TSharedRef<FAsyncCondition> Condition = MakeShared<FAsyncCondition>([]() {
           bool bReady = CheckSomething(); // 自定义检查函数
           return bReady ? EAsyncConditionResult::Complete : EAsyncConditionResult::TryAgain;
       });
       AsyncCondition(Condition, [this]() {
           // 条件满足后的回调
           ProceedWithLoading();
       });
       StartAsyncLoading();
   }
   ```
   *解释：上例中，`AsyncCondition` 会每帧调用条件 Lambda 检查 `CheckSomething()`，只有返回 `Complete` 时才执行后续回调。在此之前加载流程会暂停。*

以上示例均为典型用法，实际使用时可根据需要组合多次 `AsyncLoad`、`AsyncEvent`、`AsyncCondition` 等调用。借助 `StartAsyncLoading()` 统一启动加载，所有回调将按照注册顺序执行。如果需要重新加载或提前终止，请调用 `CancelAsyncLoading()`。通过这些接口，可以方便地在 UE5.3+ 的 Lyra 样板项目中管理异步资源加载逻辑。  

在 `AsyncMixin` 的 `AsyncLoad()` 中，如果传入的是一个**资源路径数组（例如 `TArray<FSoftObjectPath>`）**，**回调是在所有资源都加载完成后统一触发一次**，**而不是每个资源单独回调**。

```cpp
TArray<FSoftObjectPath> AssetsToLoad;
AssetsToLoad.Add(TSoftObjectPtr<UTexture2D>(...));
AssetsToLoad.Add(TSoftObjectPtr<UMaterial>(...));

// 所有资源加载完成后执行一次
AsyncLoad(AssetsToLoad, [this]() {
    // 在这里你可以用原来的软指针.Get() 拿到资源
    UE_LOG(LogTemp, Log, TEXT("全部资源加载完成"));
});
```

如果你希望**每个资源各自有加载完成时的回调逻辑**，你需要**自己循环调用单个 `AsyncLoad`**：

```cpp
for (const FSoftObjectPath& Path : AssetsToLoad)
{
    AsyncLoad(Path, [this](UObject* LoadedAsset) {
        // 每个资源加载完成时回调
        UE_LOG(LogTemp, Log, TEXT("加载完成: %s"), *GetNameSafe(LoadedAsset));
    });
}
```

⚠️ 这种做法下多个 `AsyncLoad()` 会并发排队执行，但你仍然需要最后调用 `StartAsyncLoading()` 一次来启动。
