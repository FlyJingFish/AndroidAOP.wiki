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
    com.flyjingfish.light_aop_annotation.BasePointCut baseLightAop = LightAopBeanUtils.INSTANCE.getBasePointCut(joinPoint,"com.flyjingfish.light_aop_core.cut.SingleClickCut");
    Object result = baseLightAop.invoke(joinPoint,vSingleClick);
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

然后在你原有注解之上添加 @AndroidAopPointCut(SingleClickCut.class) 注解，但是注解 ```@Retention``` 只能设置 ```RUNTIME```，```@Target``` 只能设置 ```METHOD```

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


