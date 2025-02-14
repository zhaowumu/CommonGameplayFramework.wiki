关于GF的规则我还是推荐去看大钊的系列：[《InsideUE5》GameFeatures架构（一）发展由来](https://zhuanlan.zhihu.com/p/467236675)。我对这个架构的理解就是传统游戏中DLC的概念。
通过提前设计模块化的功能来完成功能的动态扩展。拿我比较喜欢玩的一个系列：全面战争来说，每一作都会有一个叫做血腥包的DLC，如果你购买了血包，那么在战斗中你会看到满屏的血液特效和残肢断臂。
![d0156c9c319733b1ebcd26955d69cd8d_v2-0ba22f8dc0600fb93d091ae0e87b3b2e_1440w](https://github.com/user-attachments/assets/b5f6ae1a-e242-416c-87d6-e745809705e8)

### GameFeatures 初始化
![51e80aa153e50f40aa8b13de688ea5e4_v2-4a6c6b8ec28320e9f28f89a3f2515763_1440w](https://github.com/user-attachments/assets/16831431-e41b-4a74-9c4b-050414da2aa4)

### GF加载策略
Subsystem内部会创建一个Policy策略对象来负责决定哪些GF应该加载，哪些是被禁用的，也可用来决定在服务端和客户端是否应该允许加载某些插件。 引擎已经内建实现了一个默认的策略对象UDefaultGameFeaturesProjectPolicies，默认是会加载所有的GF插件。如果我们需要自定义自己的策略，比如某些GF插件只是用来测试的，后期要关闭掉，就可以继承重载一个自己的策略对象，如UMyGameFeaturesProjectPolicies。在里面可以实现自己的过滤器和判断逻辑。
![c3bac1b8925c10dbe42aaa4bd9dacd69_v2-979c317740057482730d1e30869f6e92_1440w](https://github.com/user-attachments/assets/43336a11-a084-4acc-b552-fc2ad7c7e214)

**配置GF加载策略**
一般的应用场景是，根据自己游戏的需要灵活的定义额外的配置项，比如游戏版本、补丁修复、游戏活动、AB测试等。举个例子，假设2.0版本的游戏要禁用掉以前1.0版本搞活动时的一个GF插件，可以继承定义一个我们自己的Policy对象，然后在Init里的过滤器里实现自己的筛选逻辑，比如截图里就示例了根据uplugin里的MyGameVersion键来指定版本号，然后对比。

这里要注意的是，要先在项目设置里配置上Additional Plugin Metadata Keys，才能把uplugin文件里的自定义键识别解析到PluginDetails.AdditionalMetadata里，才可以进行后续的判断。至于要添加什么键，就看各位自己的项目需要了。

![c25e3b62615039a5f4f19eca81aec7e0_v2-e280eb0da53a6fa99d78281ccf419b4c_1440w](https://github.com/user-attachments/assets/6dc8a6f9-2507-48d3-87ef-13a1f95b3597)

在GF.uplugin文件里可以加上自定义的项：

![3e356536990d61b0858e1f80a59327df_v2-8d6a84eba574bf5b65d248d9ac3df138_1440w](https://github.com/user-attachments/assets/8ad5fc96-d32a-4877-8c66-5b3901526b0f)

在代码里获取项的值进行判断：
```cpp
UCLASS()
class LEARNGF_API UMyGameFeaturesProjectPolicies : public UGameFeaturesProjectPolicies
{
    GENERATED_BODY()
public:
    //~UGameFeaturesProjectPolicies interface
    virtual void InitGameFeatureManager() override;
    virtual void GetGameFeatureLoadingMode(bool& bLoadClientData, bool& bLoadServerData) const override;

    virtual TArray<FPrimaryAssetId> GetPreloadAssetListForGameFeature(const UGameFeatureData* GameFeatureToLoad) const { return TArray<FPrimaryAssetId>(); }
    virtual bool IsPluginAllowed(const FString& PluginURL) const { return true; }
    //~End of UGameFeaturesProjectPolicies interface
};
//自定义的写法，和UDefaultGameFeaturesProjectPolicies的默认写法差不多
void UMyGameFeaturesProjectPolicies::InitGameFeatureManager()
{
    auto AdditionalFilter = [&](const FString& PluginFilename, const FGameFeaturePluginDetails& PluginDetails, FBuiltInGameFeaturePluginBehaviorOptions& OutOptions) -> bool
    {   //可以自己写判断逻辑
        if (const FString* myGameVersion = PluginDetails.AdditionalMetadata.Find(TEXT("MyGameVersion")))
        {
            float verison = FCString::Atof(**myGameVersion);
            if (verison > 2.0)
            {
                return true;
            }
        }
        return false;
    };

    UGameFeaturesSubsystem::Get().LoadBuiltInGameFeaturePlugins(AdditionalFilter);  //加载内建的所有可能为GF的插件
}
```
再来说一下Policy对象里面比较重要的几个方法：

* GetPreloadAssetListForGameFeature，返回一个GF进入Loading要预先加载的资产列表，方便预载一些资产，比如数据配置表之类的。
* IsPluginAllowed，可重载这个函数来进一步判断某个插件是否允许加载，可以做更细的判断。

### GFS设置 - UGameFeaturesSubsystemSettings
关于项目设置里GF的设置，是由UGameFeaturesSubsystemSettings对象来定义的。里面目前有两个键比较重要：

* GameFeaturesManagerClassName，可以自定义Policy子类，上文已经讲述过了。
* AdditionalPluginMetadataKeys，只有在这里面定义的配置项才会从uplugin里被解析。

![597dcb3fd478aed3c86d59eecc9e5783_v2-07c29e6d01271e08d2da1d6368839d61_1440w](https://github.com/user-attachments/assets/8e211067-54dd-47b6-887d-cf0132e954c5)

当然里面也有别的键可以自己配置，甚至可以自己扩展新的配置项。

### GFD Asset Manager 配置
在创建完Policy对象之后，Subsystem会开始在内部配置AssetManager来识别GFD对象。GameFeature强烈依赖AM来识别加载资产，因此AssetManager的配置里一定要添加GFD的主资产类型，此项一般来说在创建完GF后默认就已配置好。但如果你是手动迁移的GF插件到一个新项目，就要好好检查一下了。

![image](https://github.com/user-attachments/assets/b822c922-6a3f-4be4-a0d7-cac5af343a15)

只有配置了上述选项，才能在后续正确的加载该GFD资产：

如果深究代码，体现该逻辑的地方就在于，但是也请注意LoadGameFeatureData是在后续GF的状态机Registered的时候加载，这个时候提前亮相只是说明跟之后的关联。而且只有通过Policy的Filters的GF插件，之后才有机会被尝试加载。

### 加载解析GF.uplugin
在上文的UDefaultGameFeaturesProjectPolicies::InitGameFeatureManager()最后一步是UGameFeaturesSubsystem::Get().LoadBuiltInGameFeaturePlugins(AdditionalFilter);，会遍历当前项目Plugins目录下所有插件，然后尝试加载其中的GF插件：
```cpp
void UGameFeaturesSubsystem::LoadBuiltInGameFeaturePlugins(FBuiltInPluginAdditionalFilters AdditionalFilter)
{
    TArray<TSharedRef<IPlugin>> EnabledPlugins = IPluginManager::Get().GetEnabledPlugins();
    for (const TSharedRef<IPlugin>& Plugin : EnabledPlugins)//遍历所有插件
    {
        LoadBuiltInGameFeaturePlugin(Plugin, AdditionalFilter);
    }
}
```
而LoadBuiltInGameFeaturePlugin正是加载GF插件最关键的函数：
```cpp
void UGameFeaturesSubsystem::LoadBuiltInGameFeaturePlugin(const TSharedRef<IPlugin>& Plugin, FBuiltInPluginAdditionalFilters AdditionalFilter)
{
    const FString& PluginDescriptorFilename = Plugin->GetDescriptorFileName();
    if (!PluginDescriptorFilename.IsEmpty() && FPaths::ConvertRelativePathToFull(PluginDescriptorFilename).StartsWith(GetDefault<UGameFeaturesSubsystemSettings>()->BuiltInGameFeaturePluginsFolder) && FPaths::FileExists(PluginDescriptorFilename))//写死了GF必须待在“GameFeatures”目录下
    {
        const FString PluginURL = TEXT("file:") + PluginDescriptorFilename;
        if (GameSpecificPolicies->IsPluginAllowed(PluginURL))   //Policy是否允许该插件
        {
            FGameFeaturePluginDetails PluginDetails;
            if (GetGameFeaturePluginDetails(PluginDescriptorFilename, PluginDetails))//读取json的uplugin文件信息
            {
                FBuiltInGameFeaturePluginBehaviorOptions BehaviorOptions;
                bool bShouldProcess = AdditionalFilter(PluginDescriptorFilename, PluginDetails, BehaviorOptions);//进行过滤器判定
                if (bShouldProcess)
                {
                    UGameFeaturePluginStateMachine* StateMachine = GetGameFeaturePluginStateMachine(PluginURL, true);//创建状态机
                    const EBuiltInAutoState InitialAutoState = (BehaviorOptions.AutoStateOverride != EBuiltInAutoState::Invalid) ? BehaviorOptions.AutoStateOverride : PluginDetails.BuiltInAutoState;
                    const EGameFeaturePluginState DestinationState = ConvertInitialFeatureStateToTargetState(InitialAutoState);

                    if (StateMachine->GetCurrentState() >= DestinationState)
                    {
                        // If we're already at the destination or beyond, don't transition back
                        LoadGameFeaturePluginComplete(StateMachine, MakeValue());
                    }
                    else
                    {
                        StateMachine->SetDestinationState(DestinationState, FGameFeatureStateTransitionComplete::CreateUObject(this, &ThisClass::LoadGameFeaturePluginComplete));//更新到目标的初始状态
                    }

                    if (!GameFeaturePluginNameToPathMap.Contains(Plugin->GetName()))
                    {
                        GameFeaturePluginNameToPathMap.Add(Plugin->GetName(), PluginURL);
                    }
                }
            }
        }
    }
}
```

在通过Policy的初步只根据文件名判定之后，就可以进行下一步的插件信息加载解析。只有解析了GF.uplugin之后，才有足够的键值信息来判断这个GF插件是否应该加载或者是禁用掉。GF插件的识别是从解析.uplugin文件开始的。我们可以手动编辑这个json文件来详细的描述GF插件。这里有几个键值得一说：
* BuiltInInitialFeatureState，这个GF被识别后默认初始的状态，共有4种。如果你设为Active，就代表这个GF就是默认激活的。关于GF的状态我们稍后再详细说说。
* AdditionalMetadata，这个刚才已经讲过了被Policy识别用的。
* PluginDependencies，我们依然可以在GF插件里设置引用别的插件，别的插件可以是普通的插件，也可以是另外的GF插件。这些被依赖的插件会被递归的进行加载。这个递归加载的机制跟普通的插件机制也是一致的。
* ExplicitlyLoaded=true，必须为true，因为GF插件是被显式加载的，不像其他插件可能会默认开启。
* CanContainContent=true，必须为true，因为GF插件毕竟至少得有GFD资产。

![241f83747ab78d33f04116955a1af0a9_v2-75aae33e585f00dd6b0c101d285aa428_1440w](https://github.com/user-attachments/assets/4e9a47c2-e70f-445c-a3f2-85144ddc9654)

### 初始化流程梳理
整个GF框架初始化的代码的逻辑梳理成图就是：

![4410bef2afc1ca6fa1ecab143e4f15a6_v2-96d6ed62d48871fe9f6d1cda3b297af4_1440w](https://github.com/user-attachments/assets/a1c8faf7-b47a-4455-8af2-7f6de40fc60c)

**思考：为何Policy对象要有IsPluginAllowed和AdditionalFilter的两遍过滤？**

这个问题比较简单，因为初始的IsPluginAllowed判定只是根据PluginURL即插件的uplugin文件路径来进行的判定，依据的信息只是简单的文件名。如果在此步就可以过滤掉想禁用的GF插件，就可以避免后续的GF.uplugin文件加载解析了，提高一点点性能。当然对于更加细致化的GF插件管理策略（如游戏版本、活动信息等），这些信息就只能存在uplugin的自定义键值对里了。就只能等到读取插件信息之后，才能进行AdditionalFilter的判断。


### GameFeature的4个状态

对每一个GF而言，我们在使用的过程中，能够使用到的GF状态就4个：Installed、Registered、Loaded、Active。这4个状态之间可以双向转换以进行加载卸载。

![62038fc568010292a4c98bee9fb16312_v2-baf0127492ec48264f1270a7b967885b_1440w](https://github.com/user-attachments/assets/6ff78b24-b7a4-4f21-9a8d-9e16d2e12ceb)

State|说明
---|:--:
Installed|插件在本地存储中（即在硬盘驱动器上），但他尚未注册、加载、激活（在Content中不显示）
Registered|插件中的资产为已知，但尚未被加载，除了处于发现的原因之外（它尚未对游戏产生影响）
Loaded|插件被加载到内存中，并在某些游戏系统中注册，但尚未激活，不影响Gameplay
Active|插件已加载并完全激活，正在对游戏产生影响

继续谈到状态之间的转换，也要注意GF状态的切换流程是一条双向的流水线，可以往加载激活的方向前进，在下图上是用黑色的箭头来表示；也可以往失效卸载的方向走，图上是红色的线表示。而箭头上的文字其实就是一个个GFS类里已经提供的GF加载卸载API。 双向箭头中间的圆角矩形表示的是状态，绿色的状态是我们能看见的，但其实内部还有挺多过渡状态的。过渡状态的概念后面也会解释。值得注意的是，UE5预览版增加了一个Terminal状态可以把整个插件的内存状态释放掉。

![6aae08ae7fa29f6c4cc00f227a16e2fb_v2-d67731c19467330cff71f51e2698705c_1440w](https://github.com/user-attachments/assets/259e7df3-ceee-4c70-85f1-74752f44939f)

##### 状态监听
为了扩展需要，GFS还提供了状态监听的回调对象，方便我们扩展需要。用法也很简单，自定义一个类继承自UGameFeatureStateChangeObserver，然后重载那4个方法，之后把这个对象通过AddObserver注册给GFS就可以了，就是一个很简单的观察者模式。

![df0f042b727047d8ea9305302c5dee07_v2-b2c2d9d4744ce09ede538735d0cfa6e6_1440w](https://github.com/user-attachments/assets/f7bf0a0c-b634-41dd-b199-2fb98f203591)


* GF激活的时候，会执行Action::OnGameFeatureActivating()；
* GF取消激活的时候，执行Action:: OnGameFeatureDeactivating()。

因此一个GFA典型的动作发生在OnGameFeatureActivating和OnGameFeatureDeactivating这两个回调上，正如BeginPlay和EndPlay相对于Actor的作用一样。

### AddComponents GFA
在日常的GF使用中，其中最频繁使用的一个GFA就是UGameFeatureAction_AddComponents

**应用方式**
整体的应用方式其实也挺简单明了，Game Feature里的AddComponents Action，给CoreGame里的Actor添加组件。值得注意的是，多个不同GameFeature可以一起发挥作用，给CoreGame里的同一个Actor添加组件。因此也得注意一下，有可能不同的Component被添加到同一个Actor身上后在逻辑上会起冲突。所以在设计实现Component的时候，要注意尽量把组件的逻辑拆分设计的独立一点，不要依赖别的组件，也不要去给别的组件捣乱，不要用某些黑科技修改Actor的默认行为。

![5204cc229873e94b638fb13b6cfcb4a4_v2-f8ca8a7cd3ba72ae752c45eaf16ffc63_1440w](https://github.com/user-attachments/assets/6032f0fb-367a-4135-8adb-36f1862d4c6f)

**AddComponents作用机制**
现在来详细说一下AddComponents的作用机制，这些都是在ModularGameplay模块中UGameFrameworkComponentManager来实现的，我们注意到它是从GameInstanceSubsystem继承下来的，因此它是只能在游戏内运行时使用的。GFCM内部的实现还是蛮复杂和精巧的，可以做到在一个GF激活后，会把激活前已经存在场景中Actor，还有激活后新生成的Actor，都会被正确的添加上Component。

![8b301edb58666907851c4d80b7f04aa2_v2-5bf901eb977a93def1f04c75c5b2623b_1440w](https://github.com/user-attachments/assets/509e8fc6-08fc-48eb-87ee-f867b6ccde4d)

这个顺序无关的逻辑是怎么做到的呢？关键的逻辑分为两大部分:

前文反复提过只有那些调用了AddReceiver的Actor才可以正常的被AddComponents，那AddReceiver的调用到底内部做的是什么事情呢？最终代码如下：

* 可以看到GFCM里的成员变量TMap<FComponentRequestReceiverClassPath, TSet<UClass*>> ReceiverClassToComponentClassMap记录了ActorClass-ComponentClass集合的映射，代表一个类型的Actor可以在上面添加多个不同的Component实例。FComponentRequestReceiverClassPath其实就是一个TArray<FName>，从OuterPackage到自身类的名字字符串路径而已，用来唯一定位一个类。

* 如果发现这个ActorClass已经在GFD的Action里被注册过(ReceiverClassToComponentClassMap里有值)，那说明Action的激活发生在SpawnActor之前，这个时候新生成的Actor身上就可以直接添加相对应的组件了，因此就可以CreateComponentOnInstance了。

* 可以注意到AllReceivers的添加，用WITH_EDITOR包了起来，说明这个只在编辑器模式下发生，在Runtime下不发生。那有同学就问了，如果我是先SpawnActor，然后再激活GF，这个时候AddReceiver好像就没有起作用啊？你的疑问是正确的，确实在runtime模式下，其实这个时候AddReceiver是空的，并不会添加组件。这也正常，毕竟这个时候GF还不知道会不会被激活呢。大家可能最奇怪的是，这个时候AddReceiver为什么不做一点记录呢？这个问题我们等到讲解完Action里AddComponents Action激活的的逻辑后再对照着来看会更清楚一些。

```CPP
void UGameFrameworkComponentManager::AddReceiverInternal(AActor* Receiver)
{
#if WITH_EDITOR
    AllReceivers.Add(Receiver); //编辑器模式下记录，发出警告
#endif

    for (UClass* Class = Receiver->GetClass(); Class && Class != AActor::StaticClass(); Class = Class->GetSuperClass())
    {
        FComponentRequestReceiverClassPath ReceiverClassPath(Class);
        if (TSet<UClass*>* ComponentClasses = ReceiverClassToComponentClassMap.Find(ReceiverClassPath)) //如果已经注册过
        {
            for (UClass* ComponentClass : *ComponentClasses)
            {
                if (ComponentClass)
                {
                    CreateComponentOnInstance(Receiver, ComponentClass);
                }
            }
        }
        //...
    }
}
```
**AddComponentRequest的作用机制**

根据前文的介绍，每个GFA在Activating的时候都会调用OnGameFeatureActivating。而对于UGameFeatureAction_AddComponents这个来说，其最终会调用到AddToWorld。

```CPP
void UGameFeatureAction_AddComponents::AddToWorld(const FWorldContext& WorldContext, FContextHandles& Handles)
{
    UWorld* World = WorldContext.World();
    UGameInstance* GameInstance = WorldContext.OwningGameInstance;
    if ((GameInstance != nullptr) && (World != nullptr) && World->IsGameWorld())
    {
        if (UGameFrameworkComponentManager* GFCM = UGameInstance::GetSubsystem<UGameFrameworkComponentManager>(GameInstance))
        {
            const ENetMode NetMode = World->GetNetMode();
            const bool bIsServer = NetMode != NM_Client;
            const bool bIsClient = NetMode != NM_DedicatedServer;
            for (const FGameFeatureComponentEntry& Entry : ComponentList)
            {
                const bool bShouldAddRequest = (bIsServer && Entry.bServerComponent) || (bIsClient && Entry.bClientComponent);
                if (bShouldAddRequest)
                {
                    if (!Entry.ActorClass.IsNull())
                    {
                        TSubclassOf<UActorComponent> ComponentClass = Entry.ComponentClass.LoadSynchronous();
                        if (ComponentClass)
                        {   //真正发生调用
                            Handles.ComponentRequestHandles.Add(GFCM->AddComponentRequest(Entry.ActorClass, ComponentClass));
                        }
                        else if (!Entry.ComponentClass.IsNull())
                        {
                        }
                    }
                }
            }
        }
    }
}
```

在判断一番是否是游戏世界，是否服务器客户端之类的配置之后。最后真正发生发生的作用是

`Handles.ComponentRequestHandles.Add(GFCM->AddComponentRequest(Entry.ActorClass, ComponentClass));`

因此真正的逻辑就在里面：

```CPP
TSharedPtr<FComponentRequestHandle> UGameFrameworkComponentManager::AddComponentRequest(const TSoftClassPtr<AActor>& ReceiverClass, TSubclassOf<UActorComponent> ComponentClass)
{
    FComponentRequestReceiverClassPath ReceiverClassPath(ReceiverClass);
    UClass* ComponentClassPtr = ComponentClass.Get();

    FComponentRequest NewRequest;
    NewRequest.ReceiverClassPath = ReceiverClassPath;
    NewRequest.ComponentClass = ComponentClassPtr;
    int32& RequestCount = RequestTrackingMap.FindOrAdd(NewRequest);
    RequestCount++;

    if (RequestCount == 1)  //第一次匹配这种组合
    {
        TSet<UClass*>& ComponentClasses = ReceiverClassToComponentClassMap.FindOrAdd(ReceiverClassPath);    //查找或注册类
        ComponentClasses.Add(ComponentClassPtr);

        if (UClass* ReceiverClassPtr = ReceiverClass.Get())
        {
            UGameInstance* LocalGameInstance = GetGameInstance();
            if (ensure(LocalGameInstance))
            {
                UWorld* LocalWorld = LocalGameInstance->GetWorld();
                if (ensure(LocalWorld))
                {
                    for (TActorIterator<AActor> ActorIt(LocalWorld, ReceiverClassPtr); ActorIt; ++ActorIt)  //遍历场景里所有该类型Actor
                    {
                        if (ActorIt->IsActorInitialized())  //已经调用过BeginPlay
                        {
#if WITH_EDITOR //只是在Editor模式下发出报错。
                            ensureMsgf(AllReceivers.Contains(*ActorIt), TEXT("You may not add a component request for an actor class that does not call AddReceiver/RemoveReceiver in code! Class:%s"), *GetPathNameSafe(ReceiverClassPtr));
#endif
                            CreateComponentOnInstance(*ActorIt, ComponentClass); //依然会创建组件
                        }
                    }
                }
            }
        }
        else
        {
            // Actor class is not in memory, there will be no actor instances
        }

        return MakeShared<FComponentRequestHandle>(this, ReceiverClass, ComponentClass);
    }

    return nullptr;
}
```
这一段代码其实有挺多细节点值得一说的：

* RequestTrackingMap是TMap<FComponentRequest, int32>的类型，可以看到Key是ReceiverClassPath和ComponentClassPtr的组合，那为什么要用int32作为Value来计数呢？这是因为在不同的GF插件里有可能会出现重复的ActorClass-ComponentClass的组合，比如GF1和GF2里都注册了A1-C2的配置。那在卸载GF的时候，我们知道也只有把两个GF1和GF2统统都卸载之后，这个A1-C2的配置才失效，这个时候这个int32计数才=0。因此才需要有个计数来记录生效和失效的次数。
* ReceiverClassToComponentClassMap会记录ActorClass-多个ComponentClass的组合，其会在上文的AddReceiver的时候被用来查询。
* 同样会发现根据代码逻辑，ensureMsgf这个报错也只在WITH_EDITOR的时候才生效。在Runtime下，依然会不管不顾的根据GFA里的配置为相应ActorClass类型的所有Actor实例添加Component。因此这个时候我们明白，AddReceiver的调用准确的说不过是为了GF生效后为新Spawn的Actor添加一个依然能添加相应组件的机会。
* 返回值为何是TSharedPtr<FComponentRequestHandle>？又为何要Add进Handles.ComponentRequestHandles？其实这个时候就涉及到一个逻辑，当GF失效卸载的时候，之前添加的那些Component应该怎么卸载掉？所以这个时候就采取了一个办法，UGameFeatureAction_AddComponents这个Action实例里（不止一个，不同的GF会生成不同的UGameFeatureAction_AddComponents实例）记录着由它创建出来的组件请求，当这个GF被卸载的时候，会触发UGameFeatureAction_AddComponents的析构，继而释放掉TArray<TSharedPtr<FComponentRequestHandle>> ComponentRequestHandles;，而这是个智能指针，只会在最后一个被释放的时候（其实就是最后一个相关的GF被卸载时候）,才会触发FComponentRequestHandle的析构，继而在GFCM里真正的移除掉这个ActorClass-ComponentClass的组合，然后在相应的Actor上删除Component实例。

```CPP
FComponentRequestHandle::~FComponentRequestHandle()
{
    UGameFrameworkComponentManager* LocalManager = OwningManager.Get();
    if (LocalManager)
    {
        if (ComponentClass.Get())
        {
            LocalManager->RemoveComponentRequest(ReceiverClass, ComponentClass);
        }
        if (ExtensionHandle.IsValid())
        {
            LocalManager->RemoveExtensionHandler(ReceiverClass, ExtensionHandle);
        }
    }
}
```

RemoveComponentRequest的逻辑我就不演示了。在这个时候我们可以来回聊之前的两个问题了：

思考：为何AddReceiver在Runtime下不先记录Receiver的实例呢？

反过来问，假如每次AddReceiver的时候都调用AllReceivers.Add(Receiver)，而RemoveReceiver的时候调用AllReceivers.Remove(Receiver)，会怎么样？一是直接可以想到的是在GF还没有生效的时候，这个时候每次添加和移除其实都是在消耗性能，因此在GF生效前的Actor应该至少工作地和原本的消耗一致！二是既然已经在GFA里配置了ActorClass，但是就假如忘记了AddReceiver会怎么样呢？要嘛忽略掉不添加组件，要嘛依然添加组件。前者运作起来会有点限制，假如想给一个现成的项目的Actor添加Component，原项目不做修改的话就达成不了了，这就限制了GF被动态加载的能力。因此尽管还是有点灰色漏洞（GF生效后新SpawnActor不会添加组件），但是也尽量在编辑器模式下给出警告了，至少可以部分工作。

思考：为何要用FComponentRequestReceiverClassPath来Hash而不是直接从UClass*获得Hash?

有些人可能会疑惑ReceiverClassToComponentClassMap为何不能是TMap<UClass*, TSet<UClass*>>? 其实这是因为在GF里配置UGameFeatureAction_AddComponents的时候，用的是弱引用。用TSoftClassPtr弱引用而不是UClass*这种强引用的原因是，这个时候这个GF插件只是配置一个规则，不应该强制引用别的插件模块里的ActorClass。想获得一个UClass*对象，就必须加载特定的模块才能获得这个指针。因此你看上面AddComponentRequest的两个参数都是TSoftClassPtr。对于TSoftClassPtr，其内部本质其实就是字符串路径，因此可以直接解析赋给FComponentRequestReceiverClassPath。那为何Component就可以是UClass*了呢？因为AddComponentRequest这个时候是GF生效的时候，其作用就是要添加相应的Component实例，这个时候当然就必须得加载了。ComponentClass.Get()的调用时机也刚刚好。当已经在ReceiverClassToComponentClassMap里添加完数据，真正要添加组件之前，还要先测试一下if (UClass* ReceiverClassPtr = ReceiverClass.Get())的返回值，这个时候如果Get的值是null的话，说明这个ActorClass还不在内存中，即是有可能这个ActorClass所在的Module还没有加载进来。那就现在不生效，等之后这个Module加载进来后，该ActorClass的BeginPlay调用继而调用AddReceiver之后，到那时就自然再添加组件。而GFA里配置的Component，一般不会定义在别的模块里（想想要真那样，那这个GF定义的规则保证性也太弱了），因此这里ComponentClass就直接是UClass*了。一个小小的点，这里确实有挺多的弯弯绕绕的设计纠结点，希望我的讲述不会让你更加的迷糊。

```CPP
USTRUCT()
struct GAMEFEATURES_API FGameFeatureComponentEntry
{
    GENERATED_BODY()

    // The base actor class to add a component to
    UPROPERTY(EditAnywhere, Category="Components", meta=(AllowAbstract="True"))
    TSoftClassPtr<AActor> ActorClass;   //弱引用

    // The component class to add to the specified type of actor
    UPROPERTY(EditAnywhere, Category="Components")
    TSoftClassPtr<UActorComponent> ComponentClass;//弱引用

    //...
};  

FComponentRequestReceiverClassPath(const TSoftClassPtr<AActor>& InSoftClassPtr) //解析路径
{
    TArray<FString> StringPath;
    InSoftClassPtr.ToString().ParseIntoArray(StringPath, TEXT("."));
    Path.Reserve(StringPath.Num());
    for (const FString& StringPathElement : StringPath)
    {
        Path.Add(FName(*StringPathElement));
    }
}
```

### UGameFrameworkComponent

在两大部分之后，再加一个挺重要的部分。ModularGamepla模块其实还帮我们预定义了一些很方便用到的组件。因为一般来说我们想在组件里写一些逻辑的话，常常就需要获得Owner Actor的引用，因此这些写好的组件其实就是帮你写好了一些GetGameMode之类的便利方法而已。但是也推荐我们自己想要定义的组件可以从这些继承。这里以UPawnComponent为例：

```CPP
UCLASS()
class MODULARGAMEPLAY_API UPawnComponent : public UGameFrameworkComponent
{
    GENERATED_BODY()
public:
    UPawnComponent(const FObjectInitializer& ObjectInitializer);

    template <class T>
    T* GetPawn() const
    {
        return Cast<T>(GetOwner());
    }

    template <class T>
    T* GetPawnChecked() const
    {
        return CastChecked<T>(GetOwner());
    }

    template <class T>
    T* GetPlayerState() const
    {
        return GetPawnChecked<APawn>()->GetPlayerState<T>();
    }

    template <class T>
    T* GetController() const
    {
        return GetPawnChecked<APawn>()->GetController<T>();
    }
};
```

我把注释和断言都删除了。代码看着简单，但确实挺便利的。否则我们自己创建的Component，想获取外部的Actor再进行一下类型的转换，总得麻烦再写一个胶水函数。这下省了一些事。

### 那如何定义Component？

那AddComponent的Component部分，我们怎么定义哪些Component以便添加到Actor身上呢？一般来说，我们想要影响CoreGame的方式主要就是通过不同的Component，因此我们就得在游戏逻辑的各个部分定义不同功能的组件，例如UI，动画，输入绑定，GAS等。Component的BeginPlay和EndPlay也是逻辑的入口和出口，对应GF的Activating和Deactivating。我们可以在这里相应的进行一些逻辑。这里我示范了一个功能，做一个UI的组件，往屏幕上添加一个UMG，代码也是非常简单的。

```CPP
void UViewportWidgetComponent::BeginPlay()
{
    Super::BeginPlay();

    Widget = CreateWidget(GetGameInstance<UGameInstance>(), WidgetClass);   //这个组件生效的时候创建UI
    if (Widget)
    {
        Widget->AddToViewport(ZOrder);
    }
    ApplyInputMode(NewInputMode);
}

void UViewportWidgetComponent::EndPlay(const EEndPlayReason::Type EndPlayReason)
{
    Super::EndPlay(EndPlayReason);

    if (Widget)
    {
        Widget->RemoveFromParent();//这个组件失效的时候销毁UI
        Widget = nullptr;
    }

    ApplyInputMode(RevertInputMode);
}
```

Component里面一般会写的逻辑有一种是会把Owner的事件给注册进来，比如为Pawn添加输入绑定的组件，会在UActorComponent的OnRegister的时候，把OwnerPawn的Restarted和ControllerChanged事件注册进来监听，以便在合适时机重新应用输入绑定或移除。这里我是想向大家说明，这也是编写Component的一种常用的范式，提供给大家参考。

```CPP
void UPlayerControlsComponent::OnRegister()
{
    Super::OnRegister();

    UWorld* World = GetWorld();
    APawn* MyOwner = GetPawn<APawn>();

    if (ensure(MyOwner) && World->IsGameWorld())
    {
        MyOwner->ReceiveRestartedDelegate.AddDynamic(this, &UPlayerControlsComponent::OnPawnRestarted);
        MyOwner->ReceiveControllerChangedDelegate.AddDynamic(this, &UPlayerControlsComponent::OnControllerChanged);

        // If our pawn has an input component we were added after restart
        if (MyOwner->InputComponent)
        {
            OnPawnRestarted(MyOwner);
        }
    }
}
```

### Action扩展

接下来来说一下我们如何扩展Action，这也是我们很经常也很有必要要做的操作。还是老套路，《古代山谷》里也已经实现了一些挺有用的Action，相比原生的4个，新的Action都是非常有用的，比如输入映射，SpawnActor，为Actor添加Ability。我们可以这些Action开始学习借鉴如何写一个Action。

![99ac7cfd8db967f7fd5ef32b2e518743_v2-cd2bd5020244a23ba99e4e54cdb74887_1440w](https://github.com/user-attachments/assets/4e10f8dc-1b41-4bf9-9b4f-a953dc7d12c8)

在实现Action的时候有一个值得注意的地方是，因为GFS是继承于EngineSubsystem的，因此Action的作用机制也是Engine的，**因此在编辑器里播放游戏和停止游戏，这些Action其实都是在激活状态的。**因此特意有定义了一个WordActionBase的基类，专门注册了OnStartGameInstance的事件，用来在游戏启动的时候执行逻辑。当然在真正用的时候，还需要通过IsGameWorld来判断哪个世界是要发挥作用的世界。

### GameFeatrues依赖机制

这里要讲一下GameFeature跟普通的插件不一样的地方。普通的插件一般是被CoreGame所引用，用来实现CoreGame的支撑功能。而GameFeature是给已经运行的游戏注入新的功能的，因此CoreGame理论上来说应该对GameFeature的存在和实现一无所知，所以CoreGame就肯定不能引用GF，而是反过来被GF所引用。

资产的引用也是同理，GF的资产可以引用CoreGame的，但不能被反过来引用。 所以在有了GF框架之后，一个游戏的架构应该就是如图一样，底层是引擎和一些其他模块，再上面是CoreGame和一些插件。到这里为止是跟以前的方式是一样的。现在有了GF就在上面又加了一层，允许有一些GF来给CoreGame注入一些逻辑。

![7a33a072c890eb9e499e6ed7fca41ea3_v2-a3bfdd1d8b135f827754d085503c3b98_1440w](https://github.com/user-attachments/assets/223a1055-d464-46e9-a3ec-817f491849a3)

需要讲清楚这一点的原因是，当我们在扩展或自定义我们自己的类的时候，也常常会有一个疑惑，我是应该把这个我们自定义的类应该定义在哪里呢？是应该写在CoreGame还是GameFeature里？因此就必须事先理清楚依赖关系。

### 可继承扩展的类

当然，前面也讲过，你很可能也需要对GameFeature框架进行二次开发扩展。因此我也给大家列一下你有可能会需要继承下来的类：

* 决定是否加载GF的策略，**CoreGame**
* 注册到GFS里监听GF状态变化，**CoreGame**
* 为GF添加更多描述数据 UGameFeaturesSubsystemSettings::DefaultGameFeatureDataClass ，**CoreGame**
* GameFeatureAction，更多Action，**CoreGame&GF**
* GameFrameworkComponent，更多Component， **CoreGame&GF**
* ModularActor，更多Actor， **CoreGame&GF**
* IAnimLayerInterface，改变角色动画， **CoreGame&GF**

我在前面讲过我们可以扩展Actor，Component，Action。这些我们自定义的类应该定义在哪里呢？我在每个的末尾用加黑给你标明了。我们要注意，GF在未加载的时候，定义在其中的C++类是不会被加载到编辑器的，因此像Policy类是应该写在CoreGame里的。而Action和Component的扩展可以定义在GameFeature中。

### GameFeature模块协作

一些朋友可能会问一个问题，一个游戏玩法用到的模块还是挺多的，GameFeature都能和他们协作进行逻辑的更改吗？下面这个图，我列了一些模块和GameFeature的协作交互方式，大家可以简单看一下。如果有别的模块需要交互，还可以通过增加新的Action类型来实现。

![4498744bb96d58fcd77936d45979ab0f_v2-31547d8ae95b2ea17018200c90b01e2c_1440w](https://github.com/user-attachments/assets/cf116cbc-d458-425b-90f1-9813c3105a2d)

### CoreGame预留好逻辑注入点

GameFeature的出现，虽然说大大解耦了游戏玩法和游戏本体之间的联系，**CoreGame理论上来说应该对GF一无所知**，极致理想情况下，CoreGame也不需要做任何改变。但GF明显还做不到这点，还是需要你去修改CoreGame的一些代码，事先预留好逻辑的注入点。(类似游戏本体和第三方mod)

要修改的点主要有这些：

* 原先的Gameplay Actor修改为从之前的Modular里继承，或者自己手动添加AddReceiver的调用。
* 在动画方面，可以利用Anim Layer Interface，在GF里可以定义不同的动画蓝图来实现这个接口。之后在组件里Link Anim Class Layers绑定上就可以修改动画了。
* 关于数据配置，既可以用AddDataRegistrySource添加数据源到CoreGame里现有的DataRegistry里，也可以在GF里用AddDataRegistry新增新的数据注册表。

至于其他的模块部分，例如UI、输入这些，之前已经讲过可以用Action和Component的配合来做。下图以动画的注入为例子：
![5c46aa49d401609b65cb10fe21873ac7_v2-3f2664feec0674ed2da48f020c27ab28_1440w](https://github.com/user-attachments/assets/8fb98460-178d-461a-8a8b-0020276cf262)

![9317095b35cab462fdbdc61560fef6a3_v2-242aaa008ddc4336bfcd2524ee344158_1440w](https://github.com/user-attachments/assets/0e958354-cd54-4096-9519-76baea816af5)

#### 如何转换现有逻辑到GF?

这时候有一个问题出来，如果我的项目已经开发了一段时间，现在我也想在我们项目应用GameFeature，那应该怎么做呢？ 我在这里列出了一些步骤给大家参考：

* 创建Plugins/GameFeatures目录
* 创建.uplugin文件
* 资产
* * 移动资产到新的GF目录
* * 在原目录Fixup redirectors
* * 修复所有资产验证问题
* 代码
* * 创建.Build.cs
* * 迁移项目代码到GF下的Public/Private
* * 修复include路径错误
* * 修复代码引用错误
* * 在DefaultEngine.ini里加CoreRedirects +ClassRedirects=(OldName="/Script/MyGame.MyClass", NewName="/Script/MyFeature.MyClass"
可能还会遇见别的问题，但只是改变结构，应该都是比较容易解决的。祝大家好运~

### GameFeature的重新思考

GameFeature是一个新的框架，改变的更多是逻辑组织方式和项目的模块架构划分。因此就需要升级一下脑袋，重新以GameFeature的方式来思考。

* 首先面对一个项目，你需要去思考**哪些游戏功能应该可以拆分成GF？哪些是游戏的基本机制？哪些是可以动态开关的功能？** 就是确定哪些东西应该抽出来形成一个GF。
* Actor逻辑拆分到Component，重新以(组件==功能)的方式来思考，而不是所有逻辑都堆在Actor中。然后这些逻辑，在之前往往是直接写在各种Actor身上，现在你需要重新以(组件==功能)的方式来思考，在以前我们提倡Component是用来实现相对机械的独立于游戏逻辑的基础功能的，现在我们为了适应GameFeature，就需要把一部分Component用来单纯的当做给Actor动态插拔的游戏逻辑实现了。因此你需要把这些逻辑从Actor拆分到Component中去，并做好事件回调注册和转发的相应胶水衔接工作。
* 在Gameplay的各个方面考虑注入逻辑的可能，数据、UI、Input、玩法等。如果你是在做新的项目或者玩法，你在一开始设计的时候就要预想到未来支持GameFeature的可能，留好各种逻辑注入点。
进行资产区域划分，哪些是CoreGame，哪些是GameFeature。当然在资产部分，要进行区域划分，哪些是CoreGame用到的资产，哪些是只在Game Feature里使用的资产，各自划分到不同的文件夹里去。
* 考虑GF和CoreGame的通用通信机制，事件总线、分发器、消息队列等。在某些时候，你可能光是利用Action和Component还不够，为了解耦CoreGame和GF，你可能还会需要用到一些通用的通信机制，比如事件总线分发器消息队列之类的。
* PAK和DLC是对游戏主体的补充，GF是动态装载卸载功能，虽然也可通过PAK动态加载。自然的，有些人可能会想到GF跟Pak和dlc有一点点像，是不是可以结合一下呢。这里也注意要辨析一下，pak和dlc是在资产级别的补丁，一般来说是在资产内容上对游戏本体的补充。而GF是在逻辑层面，强调游戏功能的动态开关。但是GF也确实可以打包成一个pak来进行独立的分发下载加载，因此GF也是可以配合热更新来使用的。

### 注意要点

GameFeature虽然好用，也推荐大家去使用。但依然要注意一些点，免得踩坑。

* 保证GF是自包含的，不需要依赖外部。首先是怎么强调也不为过的，你在实现一个GF的时候，一定要保持一个意识，这个GF是自包含的，不需要依赖外部。当然在某些时候，GF之间也是可以互相依赖的，你要偏要用GF1给GF2里的Actor添加组件，也不是不可以，只要你在GF1的插件依赖列表里添加上GF2。
* 在代码层面，要注意一些特殊点，比如GF的StartModule会在Mounting的时候被加载一次，之后就不释放了。因此ShutdownModule不会调用，不要当做会像Deactivating那样去写逻辑。另外AddComponent的接收者Actor Class配置不要配置成Actor类本身，否则会检查场景里所有的Actor，大大影响性能。
* 我们前面说过Action是Engine级别的，这意味着GF其实也可以在Editor模式下使用，比如开启一个GF就可以在编辑器上开一个新的工具栏，但是对于Editor这种相对静态的功能，不太推荐这么折腾。
* 当然GF也不一定适合所有项目，对于玩法比较固定的游戏，比如单机游戏，或者企业项目，可能就不太适合用GF，你直接按原来的方式直接放在一起可能会更加的便利。

### 总结

最后我们来总结一下，整套GF框架其实就是给每个插件增加一个GFD资产来定义每个GF的Action列表，其中最常用的AddComponent会把ActorClass和ComponentClass的组合注册到GFCM里进行管理。

![b6c4fbac193f355c866b35394122066e_v2-9d21ee03a2eac24c40bff75a4d575d9a_1440w](https://github.com/user-attachments/assets/49ec9004-1c2c-4951-9ecf-b07304cffd6c)
