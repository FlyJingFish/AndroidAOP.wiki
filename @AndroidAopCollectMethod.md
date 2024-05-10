
#### 五、**@AndroidAopCollectMethod** 是收集直接的继承类[详细使用方式](https://github.com/FlyJingFish/AndroidAOP/wiki/@AndroidAopCollectMethod)

使用起来极其简单，示例代码已经说明了

- Kotlin

```kotlin
object InitCollect {
    private val collects = mutableListOf<SubApplication>()

    @AndroidAopCollectMethod
    @JvmStatic
    fun collect(sub: SubApplication){
      collects.add(sub)
    }
  
    //直接调这个方法 collects 集合就是有数据的
    fun init(application: Application){
        for (collect in collects) {
            collect.onCreate(application)
        }
    }
}
```

- Java

```java
public class InitCollect2 {
    private static List<SubApplication2> collects = new ArrayList<>();
    @AndroidAopCollectMethod
    public static void collect(SubApplication2 sub){
        collects.add(sub);
    }
    
    //直接调这个方法 collects 集合就是有数据的
    public static void init(Application application){
        Log.e("InitCollect2","----init----");
        for (SubApplication2 collect : collects) {
            collect.onCreate(application);
        }
    }
}
```
