欢迎使用 AndroidAOP wiki文档，点击右侧导航栏看你想看的内容👉👉👉

## 本库提供的切面方式分别有四种方式

- **@AndroidAopPointCut** 是注解切面，设置的注解加到任意一个方法上即可，当所加方法被调用时即可进入切面处理类
- **@AndroidAopMatchClassMethod** 是匹配切面，匹配到某个类的某些方法，当所在类的方法被调用时即可进入切面处理类
- **@AndroidAopReplaceClass** 是替换切面，会把设置的类的方法的所有调用处替换成替换切面类的方法
- **@AndroidAopModifyExtendsClass** 是修改继承类，会将目标类的继承类换成所注解的类
- **@AndroidAopCollectMethod** 是收集直接的继承类

### 其区别如下：
- **@AndroidAopMatchClassMethod 和 @AndroidAopPointCut 关注的是方法的执行（Method execution）**

- **@AndroidAopReplaceClass 关注的是方法的调用（Method call）**

- **注意@AndroidAopReplaceClass 和其他两种的有着本质的区别，前两种关注的是方法的执行，并且会自动保留可以执行原有逻辑的方法（即[ProceedJoinPoint](https://github.com/FlyJingFish/AndroidAOP/wiki/ProceedJoinPoint)）；**

- **@AndroidAopReplaceClass 关注的是方法的调用，是将所有调用的地方替换为您设置的类的静态方法，并且不会自动保留执行原有逻辑的方法**

- **_@AndroidAopReplaceClass 的优点在于“相当于”可以监测到某些系统方法（android.jar里的代码）的调用，前两者不具备这个特点，所以如果不是基于此种需求，建议使用 [@AndroidAopMatchClassMethod](https://github.com/FlyJingFish/AndroidAOP/wiki/@AndroidAopMatchClassMethod)_**

选择合适的方式可以写出优美的代码

[@AndroidAopMatchClassMethod是匹配切面用法](https://github.com/FlyJingFish/AndroidAOP/wiki/@AndroidAopMatchClassMethod)

[@AndroidAopPointCut是通过注解切面](https://github.com/FlyJingFish/AndroidAOP/wiki/@AndroidAopPointCut)

[@AndroidAopReplaceClass是替换方法调用](https://github.com/FlyJingFish/AndroidAOP/wiki/@AndroidAopReplaceClass)

[@AndroidAopModifyExtendsClass是修改继承类](https://github.com/FlyJingFish/AndroidAOP/wiki/@AndroidAopModifyExtendsClass)

[@AndroidAopCollectMethod是收集直接的继承类](https://github.com/FlyJingFish/AndroidAOP/wiki/@AndroidAopCollectMethod)

[ProceedJoinPoint切点相关信息](https://github.com/FlyJingFish/AndroidAOP/wiki/ProceedJoinPoint)

[切点方法返回值](https://github.com/FlyJingFish/AndroidAOP/wiki/%E5%88%87%E7%82%B9%E6%96%B9%E6%B3%95%E8%BF%94%E5%9B%9E%E5%80%BC)

[切面启示](https://github.com/FlyJingFish/AndroidAOP/wiki/%E5%88%87%E9%9D%A2%E5%90%AF%E7%A4%BA)

[常见问题](https://github.com/FlyJingFish/AndroidAOP/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)