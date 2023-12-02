## 简述

@AndroidAopMatchClassMethod 是做匹配某类及其对应方法的切面的

⚠️注意：自定义的匹配类方法切面如果是 Kotlin 代码请用 android-aop-ksp 那个库

**这个方式不同于 @AndroidAopPointCut 的地方就是不用在代码内添加任何代码，包括注解**

## 一、创建切面处理类

切面处理类需要实现 MatchClassMethod 接口，在 invoke 中处理切面逻辑

```kotlin
interface MatchClassMethod {
    fun invoke(joinPoint: ProceedJoinPoint, methodName:String): Any?
}
```

### 举例

#### 例一



#### 例二

