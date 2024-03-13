## 简述

```@AndroidAopModifyExtendsClass(value)```

这个功能比较简单，修改类的继承类，```value``` 位置填写要修改的类的全名，被注解的类就是修改后的继承类

**⚠️⚠️⚠️但需要特别注意的是修改后的继承类不可以继承被修改的类**

## 使用示例

如下例所示，就是要把 ```BaseActivity``` 的继承类替换成 ```ReplaceBaseActivity```

```kotlin
@AndroidAopModifyExtendsClass("com.flyjingfish.test_lib.BaseActivity")
abstract class ReplaceBaseActivity :AppCompatActivity() {
    override fun onResume() {
        super.onResume()
        Log.e("ReplaceBaseActivity","ReplaceBaseActivity-onResume")
    }
}
```