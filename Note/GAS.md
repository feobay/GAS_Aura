# GAS

> TO LIST: 阅读GAS源码

## GAS的主要部分

- Player State 中容纳下面的两个
- Ability System Component
- Attribute Set



## GAS常见概念的理解

### 1. Ability System Component （技能系统组件）

`AbilitySystemComponent(ASC)`是 `GAS` 系统核心，其实它也是一个 `UActorComponent`，负责处理技能系统交互，使用技能、拥有属性或接收效果的`Actor`需附着 ASC 组件。

### 2. OwnerActor 与 AvatarActor

- 若 `Actor` 需重生且保留死亡前属性或效果，`ASC` 理想位置在 `PlayerState` 上

- 但是需要提高 `PlayerState` 网络更新频率（NetUpdateFrequency），并激活自适应网络更新频率(Adaptive Network Update Frequency )。

- 若 `OwnerActor` 和 `AvatarActor` 不同，二者都应实现 `IAbilitySystemInterface` 接口，该接口有方法返回指向 `ASC` 组件的指针，`ASC` 通过此接口函数交互。

  | Character(角色) | OwnerActor（拥有的Actor）  | AvatarActor（作用的Actor） |
  | --------------- | -------------------------- | -------------------------- |
  | 玩家            | 玩家状态 PlayerState Class | 玩家角色 Character Class   |
  | 敌人            | 敌人角色 Character Class   | 敌人角色 Character Class   |

  ![image-20261124114850690](assets/AvatorActorAndOwnerActor.png)

### 3. AttributeSet （角色属性）

- 角色属性`Attributes` 由 `AttributeSet` 负责复制和设置，比如`HP`等等。

### 4. Gameplay Ability  角色能力

- 不能修改`Attributes`属性；
- 可以抽象能我们的一个能力，比如攻击敌人的能力（打人）、被攻击的能力（被打）；
- 射线检测和UI交互不能不算角色能力；

### 5. Ability Task  异步操作加载

- 比如我有一个动画蒙太奇需要等一等；

### 6. GamePlay Effect  异步操作加载

- `注意`  这是唯一能修改角色属性`Attributes`的途径

### 6. GamePlay Cue  播放

- 比如播放技能、音效等等

### 7. Gameplay Tag

- 可用于技能衔接，可以理解成一个分叉树，比如A攻击下可以接什么攻击;

> 作者：刘厚智
> 链接：https://juejin.cn/post/7433815619685285926
> 来源：稀土掘金



## GAS in Multiplayer

### **Dedicated Server** 和 **Listen Server**

有两种服务器 `Dedicated Server` 和 `Listen Server`

![image-20261124091820698](assets/DedicatedServerAndListenServer.png)

- 专用服务器(Dedicated Server)
  - 没有人类玩家
  - 不用渲染到屏幕
- 监听服务器(Listen Server)
  - 本身就是一个玩家
  - 服务器主机上的玩家有 **无延迟** 的优势



![image-20261122160957915](assets/GAS in MultiPlayer.png)

### **GAS多人网络架构**

- 服务器上有全量玩家的PlayerController(PC)、PlayerState(PS)、Pawn(P)、HUD、Widgets
- Replication是指clients从server获取数据的过程（`APlayerState::NetUpdateFrequency` 指的是从Sever复制数据到Clients的频率，100就是每秒100次）
- 所以**一个数据被标记为 `replicated`，那么客户端就不该再对这个数据做修改了**，而是直接从server同步，否则会导致client数据与server不同步

**那么如何将客户端的数据传到服务器？**

- 通过 replicate function，也叫RPC（Remote procedure calls）



### 构建ASC(AbilitySystemComponent) 和 AS(AttributeSet)

AuraEnemy直接用角色基类 `AuraCharacterBase` 的 ASC 和 AS

Player 则用 `PlayerState` 来承载 ASC(AbilitySystem) 和 AS(AttributeSet)





### Replication Mode

![image-20261124104319365](assets/ReplicationMode.png)

可以把它理解成：**多人游戏里，技能/效果的执行信息要同步给哪些客户端？**

| 模式                | 通俗理解                                                     | 例子                                                         |
| ------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **Full（完整）**    | 效果同步给所有客户端                                         | 单人游戏里，玩家放火球造成伤害。通常只需让本机看到结果，但设成 Full 也会把效果同步给所有客户端。 |
| **Mixed（混合）**   | 具体效果只同步给拥有该角色的客户端；提示信息同步给所有客户端 | 多人游戏中，玩家给自己加治疗效果：治疗效果只发给这名玩家的客户端；“正在施放治疗”之类的 Gameplay Cue，以及相关 Gameplay Tag，会发给所有客户端。 |
| **Minimal（最少）** | 不同步 Gameplay Effect；只同步提示信息和标签                 | AI 敌人给自己加一个内部增益：效果本身留在服务器处理，客户端仍能收到相关 Cue 和 Tag，以便表现动画、状态图标等。 |

这里的几个词可以这样记：

- **Gameplay Effect**：真正改变游戏状态的效果，比如扣血、回血、加速、施加持续伤害。
- **Gameplay Cue**：给玩家看的表现，比如特效、音效、动画。
- **Gameplay Tag**：描述当前状态的标签，比如“眩晕中”“正在施法”。

一句话总结：**Full 同步效果给所有人；Mixed 只把效果同步给拥有者、Cue 和 Tag 同步给所有人；Minimal 不同步效果，只同步 Cue 和 Tag。**

实际项目里，服务器通常仍负责权威的伤害和状态计算；这个选项主要影响效果相关数据如何复制到客户端。



### InitAbilityActorInfo的时机

InitAbilityActorInfo本质就是初始化 **OwnerAcotor** 和 **AvatarActor**

- OwnerAcotor : 拥有 AbilitySystemComponent 的Actor
- AvatarActor 实际角色本身（由玩家操作或AI操作）



**对于玩家来说**

`InitAbilityActorInfo` 的时机最好在  **`PossessedBy` 也就是角色被 Controller持有的时候**

- 当 OwnerActor和AvatarActor是同一个的时候，在 `PossessedBy` 和 `AcknowledgePossession` 这两个函数中调用

  - OwnerActor = Pawn
  - AvatarActor = Pawn

   ![image-20261124120555850](assets/ASCLivesOnThePawn.png)

- 当 ASC 是被设置到 `PlayerState` 上而不是角色本身时（ OwnerActor和AvatarActor不是同一个）。服务器还是在PossessedBy函数初始化；客户端得确保PlayerState有效（也就是PS里的ASC被设置好了是有效的），所以客户端只需要在 `OnRep_PlayerState` 上设置。

  - OwnerActor = PlayerState
  - AvatarActor = Pawn

   ![image-20261124121159594](assets/ASCLivesOnThePlayerState.png)

  >  `OnRep_PlayerState` 又被称为 `RepNotify` , RepNotifies 是因为某些东西被复制(Replicated)而触发的函数；显然，服务器的PlayerState被设置好的时候已经InitAbilityActorInfo了，客户端只需要在复制PlayerState的时候设置即可

**对于Enemy来说，ASC 直接在角色上，只需要在它在Level中生成的时候Init就行（BeginPlay）**

 ![image-20261124131558440](assets/EnemyASCLivesOnThePawn.png)

TIPS: **如果用的是 `Mixed Replication mode`，OwnerActor 的 Owner 必须是 Controller。**

- **OwnerActor 的 Owner 必须是 Controller。** 这里的 Owner 指 Unreal 的网络所有权关系，不是前面说的“谁持有能力系统组件”。

- 如果 `OwnerActor` 是一个 **Pawn**，调用 `PossessedBy()` 时，Unreal 通常会自动把它的网络 Owner 设为控制它的 `Controller`。
- 如果 `OwnerActor` 是 **PlayerState**，它的网络 Owner 也会自动设为对应的 `Controller`。
- 所以，如果能力系统组件放在其他类型的 Actor 上，而你使用 Mixed 模式，就要手动调用 `SetOwner(Controller)`，把这个 Actor 的网络 Owner 指向控制器。

**举例：**能力系统组件放在一个普通的 `Actor` 上时，服务器需要类似这样设置：

```
AbilityActor->SetOwner(PlayerController);
```

否则，Mixed 模式可能无法正确判断哪个客户端拥有这个 Actor，导致相关能力信息无法按预期复制给该客户端。





## AttributeSet

- 可以存在多个 AttributeSet，用来存放不同种类属性
- 也可以只有一个AttributeSet，然后里面存放所有属性，甚至可以多个actor共享一个Set，需要用啥属性就取啥

### Attributes

Attributes就是各种属性的数值，类型均为float

本课程中所有属性都放在一个set中

客户端改写Attributes Value的最佳方式是通过 应用 Gameplay Effects

**Prediction**

- 客户端不需要等待服务器的允许就能改变一个值，这个值在客户端的改变可以立刻生效
-  而服务器可以决定该修改是否有效并撤回修改

![image-20261125142730657](assets/prediction.png)



我们设计属性分为 Base Value 和 Current Value

  <img src="assets/BaseValueAndCurrentValue.png" alt="image-20261125143327065" style="zoom:50%;" />



### Attributes Accessors

```cpp
UPROPERTY(BlueprintReadOnly, ReplicatedUsing = OnRep_Health, Category = "Vital Attributes")
FGameplayAttributeData Health;
GAMEPLAYATTRIBUTE_PROPERTY_GETTER(UAuraAttributeSet, Health);
```

`GAMEPLAYATTRIBUTE_PROPERTY_GETTER` 作用是创建获取Health这个Attribute的辅助函数(如下：)

```cpp
FORCEINLINE float UMyHealthSet::GetHealth() const;

// 这两个是对应的 SETTER 和 INITTER 宏创建的
FORCEINLINE void UMyHealthSet::SetHealth(float NewVal);
FORCEINLINE void UMyHealthSet::InitHealth(float NewVal);
```



同时，我们也可以通过定义如下的宏，来一次性创建所有 `Get` / `Set` / `Init`

```cpp
#define ATTRIBUTE_ACCESSORS(ClassName, PropertyName) \
 	GAMEPLAYATTRIBUTE_PROPERTY_GETTER(ClassName, PropertyName) \
 	GAMEPLAYATTRIBUTE_VALUE_GETTER(PropertyName) \
	GAMEPLAYATTRIBUTE_VALUE_SETTER(PropertyName) \
	GAMEPLAYATTRIBUTE_VALUE_INITTER(PropertyName)

ATTRIBUTE_ACCESSORS(UAuraAttributeSet, Health)
```

 

### Effect Actor

创建一个Effect Actor，用来制作攻击特效、道具等与角色发生触碰就能影响Attributes的Actor

- 创建一个Mesh用来显示Mesh
- 创建一个 `USphereComponent` 用来参与碰撞，实现碰撞事件

实现碰撞事件最重要的是记住 `USphereComponent` 下面有两个签名

- 一个是 `Sphere->OnComponentBeginOverlap`
- 一个是 `Sphere->OnComponentEndOverlap`

写出签名之后 `ctrl + left mouse click` 之后跳转查看签名类型，然后查看签名类型对应的宏定义，从类名往后的几个参数就是我们要绑定的函数所需要的参数

```cpp
Sphere->OnComponentBeginOverlap.AddDynamic(this, &AAuraEffectActor::OnOverlap);

// 这个OnOverlap在类中的声明如下
UFUNCTION()
virtual void OnOverlap(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComponent, int32 OtherBodyIndex, bool bFromSeep, const FHitResult& SweepResult);
```



## Game UI Architecture

###  **MVC（Model-View-Controller）**

UI如何从AttributeSet中取数据？

### <img src="assets/HowUIRetrieveData.png" alt="image-20261126100737610" style="zoom:50%;" />

如果直接取的话会过于耦合，不利于维护

 <img src="assets/RetrieveDataDirectly.png" alt="image-20261126101024523" style="zoom:50%;" />

- **Model**：封装核心数据、业务规则与数据访问逻辑。
- **View**：负责界面展示与用户交互，通过数据绑定连接 ViewModel。
- **ViewModel**：暴露视图所需的状态属性与命令，协调 Model 与 View 的交互，不直接引用 View。

我们这里专门写一个类(**Widget Controller**)来从Model取数据到View

这种架构可以保证三个模块各自隔离，一个模块改变不影响另一个模块的代码

<img src="assets/View_WidgetController_Model.png" alt="image-20261126104830300" style="zoom:50%;" />



### HUD Class

![image-20261202092358677](assets/GameMode.png)

GameMod中的HUD Class，也就是 （Head Up Display），功能是在添加UI



### Broadcast Initial Values

多播委托：

Broadcast就是发送信息

创建委托可以使用下面的宏创建一个多播委托签名

```cpp
DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FOnHealthChangeSignature, float, NewHealth);
DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FOnMaxHealthChangeSignature, float, NewMaxHealth);

UPROPERTY(BlueprintAssignable, Category="GAS|Attributes")
FOnHealthChangeSignature OnHealthChanged;
	
UPROPERTY(BlueprintAssignable, Category="GAS|Attributes")
FOnMaxHealthChangeSignature OnMaxHealthChanged;

void UOverlayWidgetController::BroadcastInitialValues()
{
	
	const UAuraAttributeSet* AuraAttributeSet = CastChecked<UAuraAttributeSet>(AttributeSet);
	OnHealthChanged.Broadcast(AuraAttributeSet->GetHealth());
	OnMaxHealthChanged.Broadcast(AuraAttributeSet->GetMaxHealth());
	
}
```



### Listening for Attribute Changes

```cpp
void UOverlayWidgetController::BindCallbacksToDependencies()
{
	const UAuraAttributeSet* AuraAttributeSet = CastChecked<UAuraAttributeSet>(AttributeSet);
	
    // 这个委托的属性改变就broadcast环节从AttributeSet创建对应属性的时候就创建了，这里只是添加触发对应的委托
	// GetGameplayAttributeValueChangeDelegate 获取委托, 不是dynamic就 AddUobject, 是dynamic就AddDynamic
	AbilitySystemComponent->GetGameplayAttributeValueChangeDelegate(
		AuraAttributeSet->GetHealthAttribute()).AddUObject(this, &UOverlayWidgetController::HealthChanged);
	
	AbilitySystemComponent->GetGameplayAttributeValueChangeDelegate(
		AuraAttributeSet->GetMaxHealthAttribute()).AddUObject(this, &UOverlayWidgetController::MaxHealthChanged);
	
}


// 通过委托监听改变
void UOverlayWidgetController::HealthChanged(const FOnAttributeChangeData& Data) const
{
    // 改变之后还是通过签名广播
	OnHealthChanged.Broadcast(Data.NewValue);
}

void UOverlayWidgetController::MaxHealthChanged(const FOnAttributeChangeData& Data) const
{
	OnMaxHealthChanged.Broadcast(Data.NewValue);
}
```





## Gameplay Effects

### Intro

![image-20261203092230409](assets/GameplayEffectsIntro.png)

- **只存数据**（Data only）
- **不要继承 `UGameplayEffect`**（它是 Unreal Engine 中的类名）
- 通过以下方式改变属性：
  - **修正器**（Modifiers）
  - **执行逻辑**（Executions）
- Gameplay Effect 可以影响：
  - **属性**（Attributes）
  - **游戏玩法标签**（Gameplay Tags），例如 `Debuff.Stun`（减益·眩晕）
- 修正器的运算方式（Modifier Op）：
  - 加（Add）
  - 乘（Multiply）
  - 除（Divide）
  - 重载（Override）
- 数值的计算类型（Magnitude Calculation Type）：
  - 可缩放浮点数（Scalable Float）
  - 基于属性（Attribute Based）
  - 自定义计算类**Custom Calculation Class (MMC)**
  - **Set by Caller**：由调用者在应用效果时传入数值。

- **Executions**
  - **Gameplay Effect Execution Calculation**：游戏效果执行计算，用于执行更复杂的效果逻辑。



![image-20261203093142365](assets/GameplayEffectsIntro2.png)

- 持续时间策略（**Duration Policy**）
  - 瞬发（Instant）
  - 有延迟（Duration）
  - 永久存在（Infinite）

**GameplayEffects** 的其它特性

- 可叠加（Stacking）
- 可添加 Gameplay Tags
- 可授予角色能力
- 通常会创建一个更轻量版的类，叫做 **Gameplay Effect Spec** ：只包含执行修改所需要的核心信息

- GameplayEffects唯一真正的实例化对象是类默认对象（class default object, **CDO**）

> GameplayEffect类通常不需要子类，如果你需要灵活修改属性，应该通过修改自定义的 Modifier或Execution来操作而不是派生一个子类



### Effect Actor Improved

去掉 Mesh 和 Sphere组件，**创建一个SceneComponent作为根组件，添加Mesh和Sphere Collision的任务放在蓝图中**

这里主要就是实现一下：ApplyEffectToTarget

```cpp
void AAuraEffectActor::ApplyEffectToTarget(AActor* Target, TSubclassOf<UGameplayEffect> GameplayEffectClass)
{
	UAbilitySystemComponent* TargetASC = UAbilitySystemBlueprintLibrary::GetAbilitySystemComponent(Target);
	if (TargetASC == nullptr) return;
	check(GameplayEffectClass);
	
	FGameplayEffectContextHandle EffectContextHandle = TargetASC->MakeEffectContext();
	EffectContextHandle.AddSourceObject(this);
	FGameplayEffectSpecHandle EffectSpecHandle  = TargetASC->MakeOutgoingSpec(GameplayEffectClass, 1.f, EffectContextHandle);
	TargetASC->ApplyGameplayEffectSpecToSelf(*EffectSpecHandle.Data.Get());
	
}
```



### Instant Gameplay Effects

- 在上一节的基础上，创建一个继承于`AuraEffectActor`类 的蓝图

- 然后在这个蓝图中手动添加 MeshComponent用来放模型；

- 然后再创建一个碰撞盒体用来通过碰撞触发效果，

- 此时可以在蓝图中调用 `AuraEffectActor` 定义过的蓝图可调用函数 `ApplyEffectToTarget`, 将对应效果施加到对应的 GameplayEffects

  - 通过 `AAuraEffectActor` 的成员 `InstantGameplayEffectClass` 来设置子类

    ```cpp
    // 其定义如下，TSubClassOf<T> psub; 就是用来指向 T 对应的子类的
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category="Applied Effects")
    TSubclassOf<UGameplayEffect> InstantGameplayEffectClass;
    ```

  - 由于此时没有自定义的 **GameplayEffect(GE)** 类，所以通过UE自带的`UGameplayEffect` 派生出一个  GE 蓝图，然后GE的类里可以自定义要做哪些效果



### Duration Gameplay Effects

**想在蓝图中调用GE该怎么做？**

- 一个是 用  `UFUNCTION(BlueprintCallable)` 在声明时定义一下

- 一个是从 静态库中找已经暴露给蓝图的方法 比如下面这几个来自 `UAbilitySystemBlueprintLibrary`

  下面这几个函数可以平替掉C++中间的操作

  ![image-20261216155430623](assets/UAbilitySystemBlueprintLibrary.png)

  

### Periodic Gameplay Effects

只有 Infinite 和 hasDuration 选项有。逻辑很简单，因为Instant本身就是立刻且只生效一次，而Infinite和hasDuration效果可以多次生效



### Effect Stacking

- Aggregate by source: 限制能叠加的effect的来源种类
- Aggregate by target：限制单个目标上能叠加的 effect个数

![image-20261218143646960](assets/StackingConfig_RefreshOnSuccessfulApplication.png)

- **RefreshOnSuccessfulApplication**: 当再次应用时，重新刷新当前还未到期效果的延续时间（Duration）



### Infinite Effect Application and Removal

为了方便添加和移除

- 添加 ApplicationPolicy 和 RemovalPolicy的枚举类型
- 添加一个Map，要来记录Effect及其所应用到的ASC，这样方便移除
  - 只有是Infinite
  - 而且InfiniteRemovalPolicy设置好了要移除，才设置移除
- 移除Effect方式
  - 先通过 `UAbilitySystemBlueprintLibrary::GetAbilitySystemComponent(TargetActor)` 来获取对应的 `ASC`
  - 直接通过Tuple遍历Map，然后找对应Value是当前ASC的，先记在一个TArray中（不能直接从MAP中删除，因为边遍历边删除容器容易崩溃）
  - 然后在外面遍历Array删除



**挑战**

![image-20261221151007225](assets/6.9Challenge.png)

添加不同种类的DurationEffects进效果？

可以 把单个 `DurationGameplayEffectClass` 和 `DurationEffectApplicationPolicy` 改成一个配置数组.每个 GE 单独保存效果类、应用时机和离开重叠时是否移除。

```cpp
USTRUCT(BlueprintType)
struct AURA_API FEffectApplicationConfig
{
	GENERATED_BODY()

	UPROPERTY(EditAnywhere, BlueprintReadOnly)
	TSubclassOf<UGameplayEffect> EffectClass;

	UPROPERTY(EditAnywhere, BlueprintReadOnly)
	EEffectApplicationPolicy ApplicationPolicy =
		EEffectApplicationPolicy::DoNotApply;

	UPROPERTY(EditAnywhere, BlueprintReadOnly)
	EEffectRemovalPolicy RemovalPolicy =
		EEffectRemovalPolicy::DoNotRemove;
};
```

在 `AAuraEffectActor` 里用数组替换原来的两个 Duration 属性：

```cpp
UPROPERTY(EditAnywhere, BlueprintReadOnly, Category="Applied Effects")
TArray<FEffectApplicationConfig> DurationEffects;
```

然后在 `OnOverlap` 里遍历：

```cpp
for (const FEffectApplicationConfig& Effect : DurationEffects)
{
	if (Effect.ApplicationPolicy == EEffectApplicationPolicy::ApplyOnOverlap
		&& Effect.EffectClass)
	{
		ApplyConfiguredEffect(TargetActor, Effect);
	}
}
```

`ApplyConfiguredEffect` 内部调用应用逻辑，并把 `RemovalPolicy` 传进去。若配置为 `RemoveOnEndOverlap`，就像你现在处理 Infinite GE 一样，把成功应用的 `FActiveGameplayEffectHandle` 和目标 ASC 记录到 `ActiveEffectHandles`。`OnEndOverlap` 遍历所有配置为可移除的已记录句柄即可；这样持续时间 GE 和 Infinite GE 都能使用同一套移除逻辑。



### PreAttributeChange

- Changes to CurrentValue(只改当前值，不影响最终值)
  - before the change happens

- Triggered by changes to Attributes
  - Attributes Accessors
  - Gameplay Effects 
- Does not permanantly change the modifier, just the value returned from querying the modifier
- Later operations recalculate the Current Value from all modifiers
  - We need to clamp again（由于只该当前值不改原始值，所以只在读的时候在此处限制，我们后续想限制最终值需要在后续函数操作，比如`PostGameplayEffectExecute` ）



### PostGameplayEffectExecute

可以通过传入的参数获取各种信息

比如从Data.EffectSpec获取Source的相关信息

从Data.Target获取Target的相关信息



### CurveTable

一个GameplayEffect有时候需要一些根据条件变化的数值，比如可以根据CurveTable约定好随等级增加数值是怎样的

右键菜单->Miscellaneous->CurveTable，命名是CT开头

在创建 `EffectSpecHandle` 的时候可以传入等级（float类型）

```cpp
const FGameplayEffectSpecHandle EffectSpecHandle  = TargetASC->MakeOutgoingSpec(GameplayEffectClass, ActorLevel, EffectContextHandle);
```





## Gameplay Tags

### Gameplay Tags Introduction

![image-20261224203041466](assets/GameplayTags1.png)

- 本质是字符串。规范定义叫 具有层级结构的全局语义标签。

- 类型是 `FGameplayTag`

- 由`GameplayTagManager`管理

- 有接口函数可供自定义实现 `IGameplayTagAssetInterface`,

  ```cpp
  IGameplayTagAssetInterface
      GetOwnedGameplayTags
      HasMatchingGameplayTags
      HasAllMatchingGameplayTags
      HasAnyMatchingGameplayTags
  ```

- 一个类可以有多个Tag，所以用 `GameplayTagContainer` 容器来统计，它有个 `tag map count `的概念，（意味着容器中可以存在 同一个标签的多个实例），通过 `tag map count` 可以知道 同一标签的数量（有可能是0，因为被移除数量就成0了，所以HasTags函数是通过判断标签的数量而不是看容器中有没有标签来决定的）

- GAS的各种类都可以拥有标签

  > e.g. GameplayEffect 可以包含应用到ASC上的标签
  >
  > 一个Duration GE 应用到 一个ASC上，此时ASC就有了这个GE的Tag，GE过期消失时，对应的Tag也会被移除

- Tags还可以用于判断一个效果是否能对目标有效

  > 比如目标有个blockFire标签，你用Fire 效果时判断对方有blockFire，那么这次作用就被阻止了

- Tags应用广泛，包含各种类型

   ![image-20261224205328138](assets/GameplayTagsType.png)

- 基本用法：全局定义，然后再ASC中可以添加移除对应的Tag

  ```cpp
  // .h
  #include "MyGameplayTags.h"
  
  namespace MyGameplayTags
  {
      // 定义 Tag 的实际字符串名称和编辑器描述
      UE_DEFINE_GAMEPLAY_TAG(State_Debuff_Stun, "State.Debuff.Stun");
  }
  
  // .cpp
  
  #include "AbilitySystemComponent.h"
  #include "MyGameplayTags.h"
  
  // 1. 添加标签（例如：怪物攻击命中玩家，施加眩晕）
  void AMyCharacter::ApplyStun(UAbilitySystemComponent* TargetASC)
  {
      if (TargetASC)
      {
          // 给目标的 ASC 贴上 State.Debuff.Stun 标签
          TargetASC->AddLooseGameplayTag(MyGameplayTags::State_Debuff_Stun);
      }
  }
  
  // 2. 移除标签（例如：眩晕时间结束）
  void AMyCharacter::RemoveStun(UAbilitySystemComponent* TargetASC)
  {
      if (TargetASC)
      {
          TargetASC->RemoveLooseGameplayTag(MyGameplayTags::State_Debuff_Stun);
      }
  }
  
  // 3. 检查标签（例如：玩家按下技能键时判断是否被眩晕）
  void AMyCharacter::TryAttack(UAbilitySystemComponent* MyASC)
  {
      if (!MyASC) return;
  
      // 核心查询：只要身上有 State.Debuff 或其任意子标签（如 State.Debuff.Stun），都会返回 true
      if (MyASC->HasMatchingGameplayTag(MyGameplayTags::State_Debuff_Stun))
      {
          UE_LOG(LogTemp, Warning, TEXT("当前处于眩晕状态，无法攻击！"));
          return;
      }
  
      UE_LOG(LogTemp, Log, TEXT("成功释放攻击！"));
  }
  ```



### Creating Gameplay Tags in Editor

>  Menu bar -> Edit -> Project Settings -> Gameplay Tags

（UE5.7版本和教程中的UE5.2版本不同）点击Gameplay Tag List后面的ManageGameplayTags，然后点这个绿色+号来添加tag

![image-20261224224136726](assets/CreateGameplayTagsInEditor.png)

也可以直接进入项目的Config目录，对应的ini文件找到对应的标签来手动编辑



### Creating Gameplay Tags From DataTable

（比较推荐这种方式，方便直接在UE中修改）

- 创建好DT：进入UE的资源目录，空白处右键 -> miscellaneous(杂项) -> DataTable （DT）

- 添加DataTable中的Tags到项目中

  - Project Settings的GameplayTags
  - Gameplay Tag Table List 点击添加来添加一个DataTable，选择刚刚创建的DataTable
  - 然后再点 Manage Gameplay Tags就可以发现刚刚DT中创建的Tags被成功加入了

  ![image-20261224234816241](assets/CreatingGameplayTagsFromDataTable.png)



### Apply Gameplay Tags with Effects

在GameplayEffects有Tags选项，进入一个GE中，然后找到Component，点击添加，然后下拉新添加行的菜单栏就可以找到对应的Tags对应的各种操作

![image-20261225154426225](assets/ApplyGameplayTagsWithEffects.png)

解释下各个操作的作用

- Tags This Effect Has, 这个GE有的Tags，不会应用到别的Actor上去

  ![image-20261225154857656](assets/TagsThisEffectHas.png)

  - 子类可以继承父类的Tags，如果子类不想有某些tags可以在这里的Remove选项移除

> 后续不过多介绍，UE里有注释

- Grant Tags To Target Actor，这里设置要添加到其它Actor上的Tag，在Add中添加，编译后Combined会显示，Combined显示的是 Inherited - Removed + Added

  ![image-20261225160620549](assets/GrantTagsToTargetActor.png)

  - 我们以DurationEffect为例子
    - 如果设置单个目标可以叠加多个这种效果，由于叠加只是在延长单个效果的时间（比如原来是加10秒10攻击力），而不是说同时又几个这种效果在生效，所以tag不会叠加（不会超过1）
    - 如果设置效果不可叠加，那么多次触发Effect就相当于多次应用单独的效果，每个效果都会添加一次tag, 相当于同时存在几个这种Effect在作用（比如原来+10攻击力，现在+30，然后随着一个一个过期，逐渐变成—+20、+10、+0）（这种情况这个Tags就可以叠加到数量大于1）
  - 在InstantEffect下设置Tag，由于效果立即生效，所以效果结束，Tag就消失，所以Instant不用添加Tag

> TO LIST: 阅读GAS源码
>
> - OnGameplayEffectAppliedDelegate
> - OnAnyGameplayRemovedDelegate



### Gameplay Effect Delegates

- 每个角色都要绑定对应Effect Delegates，方便对其 `ASC` 和 `AS` 进行操作

- 先定义好 要用来绑定的委托函数，这里是头文件 `AbilitySystemCompnent.h` 中的签名 `OnGameplayEffectAppliedDelegateToSelf` ，根据签名的定义声明对应函数。委托签名定义里有Dynamic的签名 `AddDynamic`，没有的就用 `AddUObject` 

  ![image-20261228142358205](assets/DelegateSignatureDefinition.png)

- 然后在 `AuraCahracter`  和 `AuraEnemy` 调用 `InitActorInfo` 的地方（定义 `avatar actor` 和 `owner actor` 的 地方）之后绑定委托函数

  - 绑定是在 `ASC` 中进行的，所以我们将绑定行为封装在 `ASC` 中
  - 这里封装的是 `InitActorInfo`

这里用的是 `FGameplaySystemComponent` 



### Get All Assets Tags

> 在 `EffectApplied` 这个委托函数里进行。要把数据传给UI，路径是Tags -> Widget Controller -> UI。在这里我么不

- 获取Tags的方式，从EffectHandle的成员函数 `GetAllAssetTags` 获取

- `FGameplayTagContainer` 存放tags



### Broadcast Effect Asset Tags

- 首先自定义一个广播委托签名，用 `DECLARE_MULTICAST_DELEGATE_OneParam` 宏，并创建一个广播委托

  ```cpp
  // AuraASC.h
  DECLARE_MULTICAST_DELEGATE_OneParam(FEffectAssetTags, const FGameplayTagContainer& /*AssetTags*/);
  
  class ... {
    	FEffectAssetTags EffectAssetTags;
  };
  ```

- 然后在 `EffectApplied` 函数中调用委托来广播，就可以了

  ```cpp
  EffectAssetTags.Broadcast(TagContainer);
  ```

- 最后在任何你想接收Broadcast的地方调用 `EffectAssetTags`，这里以 `AddLambda` 为例

  ```cpp
  Cast<UAuraAbilitySystemComponent>(AbilitySystemComponent)->EffectAssetTags.AddLambda(
  		[](const FGameplayTagContainer& AssetTags) -> void
  		{
  			...
  		}
  	);
  ```



### UI Widget Data Table

现在要创建 `Data Table` 来将数据从 `MVC` 模型的 `WidgetController` 传入到UI中

- 在 `OverlayWidgetController` 中创建一个 `Row Structure` （继承自 `FTableRowBase`）来存放对应数据
- 在UE对应位置创建 `DT` 
- 在UI部分，Widget中，`WBP_Overlay` 的蓝图中上节已经在其对应的Controller C++父类中绑定了对应的委托，这里SetController的时候就触发了



###  Retrieving Rows From Data Tables

- 创建一个TableRow类型的蓝图类型，用来作为DataTable的一行来存放标签及对应的数据，这个结构体长这样

  ```cpp
  // OverlayWidgetController.h
  
  USTRUCT(BlueprintType)
  struct FUIWidgetRow : public FTableRowBase
  {
  	GENERATED_BODY()
  	
  	UPROPERTY(EditAnywhere, BlueprintReadOnly)
  	FGameplayTag MessageTag  = FGameplayTag();
  	
  	UPROPERTY(EditAnywhere, BlueprintReadOnly)
  	FText Message = FText();
  	
  	UPROPERTY(EditAnywhere, BlueprintReadOnly)
  	TSubclassOf<UAuraUserWidget> MessageWidget;
  	
  	UPROPERTY(EditAnywhere, BlueprintReadOnly)
  	UTexture2D* Image = nullptr;
  };
  ```

- 然后在类中添加一个DataTable成员，用来在蓝图中设置对应DataTable

  ```cpp
  UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Widget Data")
  TObjectPtr<UDataTable> MessageWidgetDataTable;
  ```

- 然后创建一个模板函数，用来通过行名（这里就是标签名），获取DataTable中的一行

  > 模板函数的定义需要直接放在头文件中，因为有些编译器不支持在cpp文件中找

  ```cpp
  // .h
  class ... {
      template<typename T>
  	T* GetDataTableRowByTag(UDataTable* DataTable, const FGameplayTag& Tag) const;  
  };
  
  template <typename T>
  T* UOverlayWidgetController::GetDataTableRowByTag(UDataTable* DataTable, const FGameplayTag& Tag) const
  {
  	return DataTable->FindRow<T>(Tag.GetTagName(),  TEXT(""));
  }
  ```

- 然后在绑定的委托函数中 调用 上面那个获取RowData的模板函数，用来在委托函数中对数据进行操作





### Broadcasting Data Table Rows

本节实现一个用来处理MessageDataRow的函数，用委托来实现

- 在 `OverlayWidgetController` 中实现

  ```cpp
  UPROPERTY(BlueprintAssignable, Category="GAS|Messages")
  FMessageWidgetRowSignature MessageWidgetRowDelegate;
  ```

- 然后在 CPP 文件里获取Tag的地方广播（Broadcast）对应Row

- 最后在Widget的蓝图里绑定对应的接收这个Broadcast的地方，此处就是在

