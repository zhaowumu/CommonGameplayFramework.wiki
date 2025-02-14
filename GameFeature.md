关于GF的规则我还是推荐去看大钊的系列：[《InsideUE5》GameFeatures架构（一）发展由来](https://zhuanlan.zhihu.com/p/467236675)。我对这个架构的理解就是传统游戏中DLC的概念。
通过提前设计模块化的功能来完成功能的动态扩展。拿我比较喜欢玩的一个系列：全面战争来说，每一作都会有一个叫做血腥包的DLC，如果你购买了血包，那么在战斗中你会看到满屏的血液特效和残肢断臂。
![d0156c9c319733b1ebcd26955d69cd8d_v2-0ba22f8dc0600fb93d091ae0e87b3b2e_1440w](https://github.com/user-attachments/assets/b5f6ae1a-e242-416c-87d6-e745809705e8)

### GameFeature的4个状态
State|说明
---|:--:
Installed|插件在本地存储中（即在硬盘驱动器上），但他尚未注册、加载、激活（在Content中不显示）
Registered|插件中的资产为已知，但尚未被加载，除了处于发现的原因之外（它尚未对游戏产生影响）
Loaded|插件被加载到内存中，并在某些游戏系统中注册，但尚未激活，不影响Gameplay
Active|插件已加载并完全激活，正在对游戏产生影响

* GF激活的时候，会执行Action::OnGameFeatureActivating()；
* GF取消激活的时候，执行Action:: OnGameFeatureDeactivating()。

因此一个GFA典型的动作发生在OnGameFeatureActivating和OnGameFeatureDeactivating这两个回调上，正如BeginPlay和EndPlay相对于Actor的作用一样。

### GameFeatures 初始化
![51e80aa153e50f40aa8b13de688ea5e4_v2-4a6c6b8ec28320e9f28f89a3f2515763_1440w](https://github.com/user-attachments/assets/16831431-e41b-4a74-9c4b-050414da2aa4)

### GF加载策略
Subsystem内部会创建一个Policy策略对象来负责决定哪些GF应该加载，哪些是被禁用的，也可用来决定在服务端和客户端是否应该允许加载某些插件。 引擎已经内建实现了一个默认的策略对象UDefaultGameFeaturesProjectPolicies，默认是会加载所有的GF插件。如果我们需要自定义自己的策略，比如某些GF插件只是用来测试的，后期要关闭掉，就可以继承重载一个自己的策略对象，如UMyGameFeaturesProjectPolicies。在里面可以实现自己的过滤器和判断逻辑。
![c3bac1b8925c10dbe42aaa4bd9dacd69_v2-979c317740057482730d1e30869f6e92_1440w](https://github.com/user-attachments/assets/43336a11-a084-4acc-b552-fc2ad7c7e214)

**配置GF加载策略**
一般的应用场景是，根据自己游戏的需要灵活的定义额外的配置项，比如游戏版本、补丁修复、游戏活动、AB测试等。举个例子，假设2.0版本的游戏要禁用掉以前1.0版本搞活动时的一个GF插件，可以继承定义一个我们自己的Policy对象，然后在Init里的过滤器里实现自己的筛选逻辑，比如截图里就示例了根据uplugin里的MyGameVersion键来指定版本号，然后对比。这里要注意的是，要先在项目设置里配置上Additional Plugin Metadata Keys，才能把uplugin文件里的自定义键识别解析到PluginDetails.AdditionalMetadata里，才可以进行后续的判断。至于要添加什么键，就看各位自己的项目需要了。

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