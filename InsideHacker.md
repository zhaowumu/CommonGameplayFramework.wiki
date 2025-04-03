* 示例 1：基础类型与引用/指针

```cpp
// TargetActor.h
UCLASS()
class ATargetActor : public AActor
{
    GENERATED_BODY()
private:
    int32 HiddenValue = 42;
    FVector SecretLocation = FVector(100, 200, 300);
    FVector& GetRef() { return SecretLocation; } // 辅助函数（正常访问）
    void SecretFunction(float DeltaTime)
	{
		UE_LOG(LogTemp, Warning, TEXT("Secret Function Called! Delta: %f"), DeltaTime);
	}
};

// HackerAccess.cpp
INSIDER_HACK_PRIVATE_MEMBER(ATargetActor, FVector, SecretLocation)
INSIDER_HACK_PRIVATE_MEMBER(ATargetActor, int32, HiddenValue)
INSIDER_HACK_PRIVATE_FUNCTION(ATargetActor, SecretFunction, void, float)

void TestBasicAccess()
{
    ATargetActor* Actor = GetWorld()->SpawnActor<ATargetActor>();
    
    // 直接访问成员变量（指针）
    FVector* pSecret = INSIDER_REF_PRIVATE_MEMBER(Actor, ATargetActor, SecretLocation);
    UE_LOG(LogTemp, Log, TEXT("Pointer Value: %s"), *pSecret->ToString());
    
    // 引用方式修改值
    INSIDER_VAR_PRIVATE_MEMBER(RefVar, Actor, ATargetActor, SecretLocation);
    RefVar = FVector(0, 0, 0); // 修改原始值

    // 访问私有变量
	int32* pValue = INSIDER_REF_PRIVATE_MEMBER(Obj, ATargetActor, HiddenValue);
	UE_LOG(LogTemp, Log, TEXT("Hacked Value: %d"), *pValue);

	// 调用私有函数
	INSIDER_PRIVATE_FUNCTION_CALL(Obj, ATargetActor, SecretFunction, 0.016f);
    
    // 验证是否成功
    check(Actor->GetRef() == FVector(0, 0, 0)); 
}
```

* 示例 2：复杂数据类型（结构体和容器）

```CPP
// TargetActor.h
USTRUCT()
struct FSecretData
{
    GENERATED_BODY()
    int32 ID;
    FString Name;
};

UCLASS()
class ATargetActor : public AActor
{
    GENERATED_BODY()
private:
    TArray<FSecretData> EncryptedList;
    TMap<FName, float> ConfigValues;
};

// HackerAccess.cpp
INSIDER_HACK_PRIVATE_MEMBER(ATargetActor, TArray<FSecretData>, EncryptedList)
INSIDER_HACK_PRIVATE_MEMBER(ATargetActor, TMap<FName, float>, ConfigValues)

void TestComplexTypes()
{
    ATargetActor* Actor = NewObject<ATargetActor>();
    
    // 操作数组
    TArray<FSecretData>* pList = INSIDER_REF_PRIVATE_MEMBER(Actor, ATargetActor, EncryptedList);
    pList->Add({1, TEXT("Hacked")});
    
    // 操作map
    TMap<FName, float>* pConfig = INSIDER_REF_PRIVATE_MEMBER(Actor, ATargetActor, ConfigValues);
    (*pConfig)[TEXT("NewKey")] = 42.0f;
    
    // 多层访问示例
    if (pConfig->Contains(TEXT("NewKey")))
    {
        UE_LOG(LogTemp, Log, TEXT("Hacked Value: %f"), pConfig->FindRef(TEXT("NewKey")));
    }
}
```

* 示例 3：带参数的方法调用（含引用/指针参数）

```CPP
// TargetActor.h
UCLASS()
class ATargetActor : public AActor
{
    GENERATED_BODY()
private:
    void ProcessData(int32& OutResult, const FVector& InputVector)
    {
        OutResult = FMath::RoundToInt(InputVector.Size());
    }
};

// HackerAccess.cpp
INSIDER_HACK_PRIVATE_FUNCTION(ATargetActor, ProcessData, void, int32&, const FVector&)

void TestParameterMethods()
{
    ATargetActor* Actor = GetWorld()->SpawnActor<ATargetActor>();
    
    // 准备参数
    int32 Result = 0;
    FVector Input(3, 4, 0); // 长度5的向量
    
    // 调用带引用参数的函数
    INSIDER_PRIVATE_FUNCTION_CALL(
        Actor,
        ATargetActor,
        ProcessData,
        Result,
        Input
    );
    
    UE_LOG(LogTemp, Log, TEXT("Processed Result: %d"), Result); // 输出5
    
    // 直接获取函数指针并调用
    auto FuncPtr = GetPrivate(::Insider::PrivateAccess::ATargetActor_ProcessData());
    (Actor->*FuncPtr)(Result, FVector(1,2,2)); // 结果变为3
}
```

* 示例 4：模板化通用访问器（高级用法）

```CPP
// UniversalAccessor.h
template<typename ClassType, typename MemberType>
FORCEINLINE MemberType& GetPrivateMemberWrapper(ClassType* Obj, FName PropertyName)
{
#if WITH_EDITOR
    if constexpr (std::is_pointer_v<MemberType>)
    {
        return *(INSIDER_REF_PRIVATE_MEMBER(Obj, ClassType, PropertyName));
    }
    else
    {
        return INSIDER_VAR_PRIVATE_MEMBER(*reinterpret_cast<MemberType**>(&Obj), ClassType, PropertyName);
    }
#endif
}

// 使用示例
void TestUniversalAccess()
{
    ATargetActor* Actor = GetWorld()->SpawnActor<ATargetActor>();
    
    // 通过模板统一访问不同类型成员
    FVector* pLocation = &GetPrivateMemberWrapper<FVector>(Actor, GET_MEMBER_NAME_CHECKED(ATargetActor, SecretLocation));
    *pLocation = FVector(-100, -200, -300);
    
    int32* pScore = &GetPrivateMemberWrapper<int32>(Actor, GET_MEMBER_NAME_CHECKED(ATargetActor, SecretScore));
    *pScore += 1000;
}
```

* 示例 5：Lambda 封装（RAII 风格）

```CPP
// 安全作用域管理示例
#define WITH_TEMP_HACK(obj, type, member, code) \
    auto _guard##__COUNTER__ = MakeUnique<FScopedHackGuard>(); \
    type& member = INSIDER_REF_PRIVATE_MEMBER(obj, type, member); \
    code

struct FScopedHackGuard {};

void SafeHackExample()
{
    ATargetActor* Actor = GetWorld()->SpawnActor<ATargetActor>();
    
    WITH_TEMP_HACK(Actor, FVector, HackedLocation, 
        // 这个作用域内有效
        HackedLocation = FVector(999, 888, 777);
        UE_LOG(LogTemp, Log, TEXT("Temporary Access: %s"), *HackedLocation.ToString());
    ); // 离开作用域后自动清理
    
    // 此时HackedLocation已失效，需重新获取
}
```