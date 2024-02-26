从 AspectJ 迁移过来也是十分简单的

## 1、注解形式的切面

### AspectJ 代码

以单击注解为例介绍下,你可能有这样一段代码

单击注解

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface SingleClick {

    long DEFAULT_INTERVAL_MILLIS = 1000;

    /**
     * @return 快速点击的间隔（ms），默认是1000ms
     */
    long value() default DEFAULT_INTERVAL_MILLIS;
}
```

单击注解切面

```java

@Aspect
public final class SingleClick$$AspectJ {
  @Pointcut("within(@com.flyjingfish.light_aop_core.annotations.SingleClick *)")
  public final void withinAnnotatedClass() {
  }

  @Pointcut("execution(!synthetic * *(..)) && withinAnnotatedClass()")
  public final void methodInsideAnnotatedType() {
  }

  @Pointcut("execution(!synthetic *.new(..)) && withinAnnotatedClass()")
  public final void constructorInsideAnnotatedType() {
  }

  @Pointcut("execution(@com.flyjingfish.light_aop_core.annotations.SingleClick * *(..)) || methodInsideAnnotatedType()")
  public final void method() {
  }

  @Pointcut("execution(@com.flyjingfish.light_aop_core.annotations.SingleClick *.new(..)) || constructorInsideAnnotatedType()")
  public final void constructor() {
  }

  @Around("(method() || constructor()) && @annotation(vSingleClick)")
  public final Object cutExecute(final ProceedingJoinPoint joinPoint,
      final SingleClick vSingleClick) {
    // 切面处理逻辑
    return result;
  }
}

```

### AndroidAOP 代码

首先创建一个处理切面的类

```kotlin
class SingleClickCut : ClickCut<SingleClick>() {//这块范型填写你原有的注解即可
    override fun invoke(joinPoint: ProceedJoinPoint, anno: SingleClick): Any? {
        //在此把逻辑代码复制过来，稍加改动即可
        return null
    }

}
```

然后在你原有注解之上添加 [@AndroidAopPointCut(SingleClickCut.class)](https://github.com/FlyJingFish/AndroidAOP/wiki/@AndroidAopPointCut) 注解，但是注解 ```@Retention``` 只能设置 ```RUNTIME```，```@Target``` 只能设置 ```METHOD```

```java
//只需添加这样一个注解即可，参数就是上边创建的切面处理类 SingleClickCut.class
@AndroidAopPointCut(SingleClickCut.class)
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface SingleClick {

    long DEFAULT_INTERVAL_MILLIS = 1000;

    /**
     * @return 快速点击的间隔（ms），默认是1000ms
     */
    long value() default DEFAULT_INTERVAL_MILLIS;
}
```

## 2、匹配某个类方法的执行过程的切面

@AndroidAopMatchClassMethod 针对的就是类似 AspectJ 中的 execution 的匹配类型，关注的是方法的执行

AndroidAOP目前只做针对某个类的方法做匹配，不做只对某个方法而不管是哪个类的匹配。因为作者觉得这样做几乎没什么意义，这么做很多时候会导致很多不想加入切面的类也会加进来，不利于大家管理控制自己代码（有点失控～）

### AspectJ 代码

例如你原来针对 ```MainActivity``` 的 ```threadTest``` 设定了切面代码，如下所示：

```kotlin

package com.flyjingfish.test

class MainActivity: BaseActivity() {
    fun threadTest(){
        Log.e("threadTest","------")
    }
}

```

AspectJ 的匹配切面代码如下：

```java

@Aspect
public class CheckAspectJ {
    private static final String TAG = "CheckAspectJ";

    @Pointcut("execution(* com.flyjingfish.test.MainActivity.threadTest())")
    public void pointcutThreadTest() {
    }

    @Around("pointcutThreadTest()")
    public void calculateFunctionTime(ProceedingJoinPoint joinPoint) throws Throwable {
        Log.i(TAG,"pointcut1 ---------calculateFunctionTime---------@Around");
        long beginTime = System.currentTimeMillis();
        joinPoint.proceed();
        long endTime = System.currentTimeMillis();
        Log.i(TAG,"pointcut1 -----------calculateFunctionTime-------运行时间:" + (endTime - beginTime));
    }
}

```

### AndroidAOP 代码

[点此看@AndroidAopMatchClassMethod详细使用方法](https://github.com/FlyJingFish/AndroidAOP/wiki/@AndroidAopMatchClassMethod)

```kotlin
@AndroidAopMatchClassMethod(
    targetClassName = "com.flyjingfish.test.MainActivity",
    methodName = ["threadTest"],
    type = MatchType.SELF
)
class MatchActivityMethod : MatchClassMethod {
    override fun invoke(joinPoint: ProceedJoinPoint, methodName: String): Any? {
        Log.e("MatchActivityMethod", "=====invoke=====$methodName")
        long beginTime = System.currentTimeMillis();
        joinPoint.proceed();
        long endTime = System.currentTimeMillis();
        return null
    }
}
```

## 3、匹配某个类方法的被调用的切面

@AndroidAopReplaceClass 针对的就是类似 AspectJ 中的 call 的匹配类型，关注的是方法的调用

### AspectJ 代码

例如你原来针对 ```Test``` 的 ```test``` 设定了切面代码，如下所示：

```kotlin

package com.flyjingfish.test

class Test() {
    fun test(){
        Log.e("threadTest","------")
    }
}

```

AspectJ 的匹配切面代码如下：

```java

@Aspect
public class CheckAspectJ {
    private static final String TAG = "CheckAspectJ";

    @Pointcut("call(* com.flyjingfish.test.Test.test())")
    public void pointcutThreadTest() {
    }

    @Before("pointcutThreadTest()")
    public void calculateFunctionTime(JoinPoint joinPoint) throws Throwable {
        
    }

    @After("pointcutThreadTest()")
    public void calculateFunctionTime2(JoinPoint joinPoint) throws Throwable {
        
    }
}

```

### AndroidAOP 代码

[点此看@AndroidAopReplaceClass详细使用方法](https://github.com/FlyJingFish/AndroidAOP/wiki/@AndroidAopReplaceClass)

```kotlin
@AndroidAopReplaceClass("com.flyjingfish.test.Test")
object ReplaceLog {
    @AndroidAopReplaceMethod("void test()")
    @JvmStatic
    fun test( tag:String, msg:String){
        
    }
}
```
