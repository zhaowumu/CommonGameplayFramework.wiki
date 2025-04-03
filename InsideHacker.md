* 示例 1：基础类型与引用/指针

```cpp
// TargetActor.h
UCLASS()
class ATargetActor : public AActor
{
    GENERATED_BODY()
private:
    FVector SecretLocation = FVector(100, 200, 300);
    FVector& GetRef() { return SecretLocation; } // 辅助函数（正常访问）
};

// HackerAccess.cpp
INSIDER_STEAL_PRIVATE_MEMBER(ATargetActor, FVector, SecretLocation)

void TestBasicAccess()
{
    ATargetActor* Actor = GetWorld()->SpawnActor<ATargetActor>();
    
    // 直接访问成员变量（指针）
    FVector* pSecret = INSIDER_REF_PRIVATE_MEMBER(Actor, ATargetActor, SecretLocation);
    UE_LOG(LogTemp, Log, TEXT("Pointer Value: %s"), *pSecret->ToString());
    
    // 引用方式修改值
    INSIDER_VAR_PRIVATE_MEMBER(RefVar, Actor, ATargetActor, SecretLocation);
    RefVar = FVector(0, 0, 0); // 修改原始值
    
    // 验证是否成功
    check(Actor->GetRef() == FVector(0, 0, 0)); 
}
```