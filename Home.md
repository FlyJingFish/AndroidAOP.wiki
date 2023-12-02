# 自定义切面

## 本库也同样支持让你自己做切面，实现起来非常简单！

### 本库通过 @AndroidAopPointCut 和 @AndroidAopMatchClassMethod 两种注解，实现自定义切面

其对应的处理切面的类是

- @AndroidAopPointCut 对应 BasePointCut
```kotlin
interface BasePointCut<T : Annotation> {
    fun invoke(joinPoint: ProceedJoinPoint, anno: T): Any?
}
```
- @AndroidAopMatchClassMethod 对应 MatchClassMethod
```kotlin
interface MatchClassMethod {
    fun invoke(joinPoint: ProceedJoinPoint, methodName:String): Any?
}
```
上边的 invoke 就是进入切面的回调，在你实现上边两个接口后在 invoke 里边写你的逻辑。详细使用方法下边有介绍

#### 一、**@AndroidAopPointCut** 是在方法上通过注解的形式做切面的，上述中注解都是通过这个做的

下面以 @CustomIntercept 为例介绍下该如何使用（⚠️注意：自定义的注解如果是 Kotlin 代码请用 android-aop-ksp 那个库）

```java
@AndroidAopPointCut(CustomInterceptCut.class)
@Target({ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
public @interface CustomIntercept {
    String[] value() default {};
}
```
- **@AndroidAopPointCut** 的 **CustomInterceptCut.class** 为您处理切面的类

- @Target 只作用在方法上，设置其他无作用
  - 对于 Java 可以设置 ElementType.METHOD 这一个
  - 对于 Kotlin 可以设置 AnnotationTarget.FUNCTION,AnnotationTarget.PROPERTY_GETTER,AnnotationTarget.PROPERTY_SETTER 这三个

- @Retention 只可以用 RetentionPolicy.RUNTIME

CustomInterceptCut 的代码如下：

CustomInterceptCut 继承自 BasePointCut，可以看到 BasePointCut 上有一泛型，这个泛型就是上边的 CustomIntercept 注解，两者是互相关联的
```kotlin
class CustomInterceptCut : BasePointCut<CustomIntercept> {
    override fun invoke(
        joinPoint: ProceedJoinPoint,
        annotation: CustomIntercept
    ): Any? {
        // 在此写你的逻辑
        return joinPoint.proceed()
    }
}
```


在这介绍下 在使用 ProceedJoinPoint 这个对象的 proceed() 或 proceed(args) 表示执行原来方法的逻辑，区别是：

- proceed() 不传参，表示不改变当初的传入参数
- proceed(args) 有参数，表示改写当时传入的参数，注意传入的参数个数，以及每个参数的类型要和切面方法保持一致
- 不调用 proceed 就不会执行拦截切面方法内的代码

在此的 return 返回的就是对应拦截的那个方法返回的

- 如果切面方法**有返回值**，这块的返回值就是切面方法返回值
- 另外如果切面方法**有返回值**，这块的返回值类型要和切面方法返回类型保持一致
- 如果切面方法**没有返回值**，这块返回什么无所谓的

**同一个方法存在多个注解或匹配切面时**

- 多个切面叠加到一个方法上时注解优先于匹配切面（下文的匹配切面），注解切面之间从上到下依次执行
- 调用 **proceed** 才会执行下一个切面，多个切面中最后一个切面执行 **proceed** 才会调用切面方法内的代码
- 在前边切面中调用 **proceed(args)** 可更新方法传入参数，并在下一个切面中也会拿到上一层更新的参数
- 最后一个非异步调用 proceed 切面的返回值（就是 invoke 的返回值）就是切入方法的返回值；

**另外请注意尽量不要把切面注解放到系统方法上，例如：Activity 的 onCreate() onResume() 等**
**即便是加了在切面处理时不要有耗时操作，joinPoint.proceed() 要正常执行，否则会出现意想不到的问题，例如：ANR**


PS：ProceedJoinPoint.target 如果为null的话是因为注入的方法是静态的，一般是 Java 的静态方法和 Kotlin 的顶层函数会出现这种情况

#### 二、**@AndroidAopMatchClassMethod** 是做匹配某类及其对应方法的切面的（⚠️注意：自定义的匹配类方法切面如果是 Kotlin 代码请用 android-aop-ksp 那个库）

**1、方法名部分不写返回值和参数类型，这样的话如果有重名方法会全部匹配到**

```java
@AndroidAopMatchClassMethod(targetClassName = "androidx.appcompat.app.AppCompatActivity",methodName = {"startActivity"},type = MatchType.EXTENDS)
public class MatchActivityMethod implements MatchClassMethod {
    @Nullable
    @Override
    public Object invoke(@NonNull ProceedJoinPoint joinPoint, @NonNull String methodName) {
        // 在此写你的逻辑 
        //不想执行原来方法逻辑，👇就不调用下边这句 
        return joinPoint.proceed();
    }
}
```

type 有两种类型（不设置默认 EXTENDS）：
- EXTENDS 表示匹配的是**继承于** targetClassName 所设置的类
- SELF 表示匹配的是 targetClassName 所设置类的**自身**

这块 ProceedJoinPoint 这个对象的 proceed() 或 proceed(args) 以及这里的返回值和上文提到的逻辑是一致的

其对应的就是下边的代码
```kotlin
abstract class BaseActivity :AppCompatActivity() {

    override fun startActivity(intent: Intent?, options: Bundle?) {
        super.startActivity(intent, options)
    }
}
```

上边表示凡是继承自 androidx.appcompat.app.AppCompatActivity 的类执行 startActivity 方法时则进行切面

⚠️注意如果你没写对应的方法或者没有重写父类的该方法则切面无效，另外对同一个类的同一个方法不要做多次匹配，否则只有一个会生效

**2、另外方法也支持精准匹配，用法如下**

这个是要匹配的类

```java
package com.flyjingfish.test_lib;

public class TestMatch {
    public void test1(int value1,String value2){

    }

    public String test2(int value1,String value2){
        return value1+value2;
    }
}

```

下边是匹配写法：

```kotlin
package com.flyjingfish.test_lib.mycut;

@AndroidAopMatchClassMethod(
        targetClassName = "com.flyjingfish.test_lib.TestMatch",
        methodName = ["void test1(int,java.lang.String)","java.lang.String test2(int,java.lang.String)"],
        type = MatchType.SELF
)
class MatchTestMatchMethod : MatchClassMethod {
  override fun invoke(joinPoint: ProceedJoinPoint, methodName: String): Any? {
    Log.e("MatchTestMatchMethod","======"+methodName+",getParameterTypes="+joinPoint.getTargetMethod().getParameterTypes().length);
    // 在此写你的逻辑 
    //不想执行原来方法逻辑，👇就不调用下边这句
    return joinPoint.proceed()
  }
}

```

匹配的写法公式： **返回值类型 方法名(参数类型,参数类型)**


- 返回值类型 可以不用写
- 方法名 必须写
- 参数类型 可以不用写，写的话用 **()** 包裹起来，多个参数类型用 **,** 隔开，没有参数就只写 **()**
- 返回值类型 和 方法名 之间用空格隔开
- 返回值类型 和 参数类型 都要用 Java 的类型表示，除了 8 种基本类型之外，其他引用类型都是 包名.类名
- 返回值类型 和 参数类型 不写的话就是不验证

下边给出 8 种基本类型 String、Unit、Any 的 Kotlin 对 Java 对应表

| Java 类型             | Kotlin 类型 |
|---------------------|:---------:|
| int                 |    Int    | 
| short               |   Short   |                
| byte                |   Byte    |                
| char                |   Char    |                
| long                |   Long    |                
| float               |   Float   |                
| double              |  Double   |                
| boolean             |  Boolean  |   
| java.lang.Integer   |   Int?    | 
| java.lang.Short     |  Short?   |                
| java.lang.Byte      |   Byte?   |                
| java.lang.Character |   Char?   |                
| java.lang.Long      |   Long?   |                
| java.lang.Float     |  Float?   |                
| java.lang.Double    |  Double?  |                
| java.lang.Boolean   | Boolean?  |   
| java.lang.String    |  String   |   
| void                |   Unit    |   
| java.lang.Void      |   Unit?   |   
| java.lang.Object    |    Any    |   

#### 匹配切面实用场景：

- 例如你想做退出登陆逻辑时可以使用上边这个，只要在页面内跳转就可以检测是否需要退出登陆

- 又或者你想在三方库某个方法上设置切面，可以直接设置对应类名，对应方法，然后 type = MatchType.SELF，这样可以侵入三方库的代码，当然这么做记得修改上文提到的 androidAopConfig 的配置

#### 切面启示

1、不知道大家有没有这样的需求，有一个接口在多处使用，这种情况大家可能写一个工具类封装一下。

其实对于这种需求，可以做一个注解切面，在切面处理时可以在请求完数据后，给切面方法传回去即可，例如：

```kotlin
@AndroidAopPointCut(CommonDataCut::class)
@Target(
    AnnotationTarget.FUNCTION
)
@Retention(AnnotationRetention.RUNTIME)
@Keep
annotation class CommonData
```
```kotlin
class CommonDataCut : BasePointCut<CommonData> {
    override fun invoke(
        joinPoint: ProceedJoinPoint,
        anno: CommonData
    ): Any? {
        // 在这写网络请求数据,数据返回后调用 joinPoint.proceed(data) 把数据传回方法
        joinPoint.proceed(data)
        return null
    }
}
```
```kotlin
@CommonData
fun onTest(data:Data){
    //因为切面已经把数据传回来了，所以数据不再为null
}
//在调用方法时随便传个null，当进入到切面后得到数据，在进入方法后数据就有了
binding.btnSingleClick.setOnClickListener {
    onTest(null)
}

```
2、另外对于切面注解是没办法传入对象什么的，或者数据是动态的，那怎么办呢？

```kotlin
@AndroidAopPointCut(CommonDataCut::class)
@Target(
    AnnotationTarget.FUNCTION
)
@Retention(AnnotationRetention.RUNTIME)
@Keep
annotation class CommonData

```
```kotlin
class CommonDataCut : BasePointCut<CommonData> {
    override fun invoke(
        joinPoint: ProceedJoinPoint,
        anno: CommonData
    ): Any? {
        if (!args.isNullOrEmpty()) {
            val arg1 = args[0] // 这个就是传入的数据，这样可以随便往切面内传数据了
            
            
        }
        return joinPoint.proceed()
    }
}

```
```kotlin
@CommonData
fun onTest(number:Int){
    
}

binding.btnSingleClick.setOnClickListener {
   //在调用方法时传入动态数据
    onTest(1)
}

```

3、假如想 Hook 所有的 android.view.View.OnClickListener 的 onClick，说白了就是想全局监测所有的设置 OnClickListener 的点击事件，代码如下：

```kotlin
@AndroidAopMatchClassMethod(
    targetClassName = "android.view.View.OnClickListener",
    methodName = ["onClick"],
    type = MatchType.EXTENDS //type 一定是 EXTENDS 因为你想 hook 所有继承了 OnClickListener 的类
)
class MatchOnClick : MatchClassMethod {
    override fun invoke(joinPoint: ProceedJoinPoint, methodName: String): Any? {
        Log.e("MatchOnClick", "=====invoke=====$methodName")
        return joinPoint.proceed()
    }
}
```

这块提示下，对于使用了 lambda 点击监听的；

ProceedJoinPoint 的 target 不是 android.view.View.OnClickListener
- 对于Java target 是 所在文件最外层的那个类的对象
- 对于Kotlin target 是 null

invoke 回调的 methodName 也不是 onClick 而是编译时自动生成的方法名，类似于这样 onCreate$lambda$14 里边包含了 lambda 关键字

对于 onClick(view:View) 的 view
- 如果是 Kotlin 的代码 ProceedJoinPoint.args[1]
- 如果是 Java 的代码 ProceedJoinPoint.args[0]

这块不在继续赘述了，自己用一下就知道了；

**总结下：其实对于所有的 lambda 的 ProceedJoinPoint.args**

- 如果是 Kotlin 第一个参数是切点所在文件最外层的那个类的对象，后边的参数就是 hook 方法的所有参数
- 如果是 Java 从第一个参数开始就是 hook 方法的所有参数

4、综上所述，其实切面能给我们开发带来很多便携之处，关键看大家怎么用了