* [基本用法](#基本用法)
* [Activity启动模式设置](#Activity启动模式设置)
* [Activity参数传递和解析](#Activity参数传递和解析)
* [Activity Intent Flag设置](#Activity-Intent-Flag设置)
* [Activity进入退出动画设置](#Activity进入退出动画设置)
* [Activity回退及返回结果](#Activity回退及返回结果)

## 基本用法

在需要导航的Activity上添加`@Destination`注解，并设置对应的route路径，然后调用`navigate`方法并传入目的地的路径即可。

```kotlin
@Destination(route=Destinations.DESTINATION_TEST)
class TestActivity : AppCompatActivity()

Butterfly.of(context).navigate(Destinations.DESTINATION_TEST)
```

> route路径可以是任意字符串常量，通常我们使用`scheme://path/xxx`这样的格式作为route地址


## Activity启动模式设置

和使用Intent启动Activity一样，Butterfly也支持设置Activity的启动模式，默认情况下使用`standard`模式启动，
通过调用`singleTop`和`clearTop`方法，可以设置为栈顶复用模式或者清除栈顶模式启动。

```kotlin
// 设置为 clearTop 模式，效果和Intent.addFlags(FLAG_ACTIVITY_CLEAR_TOP)一样
Butterfly.of(context)
    .clearTop()
    .navigate(Destinations.DESTINATION_TEST)

// 设置为 singleTop 模式，效果和Intent.addFlags(FLAG_ACTIVITY_SINGLE_TOP)一样
Butterfly.of(context)
    .singleTop()
    .navigate(Destinations.DESTINATION_TEST)
```


## Activity参数传递和解析

Butterfly支持多种参数传递方式，可通过拼接路径的形式带入额外的参数，或者通过调用`params`方法手动传入参数，
或者在调用`navigate`方法时传入参数，或者混合使用都可以。

```kotlin
//拼接路径带入参数
Butterfly.of(this).navigate(Destinations.DESTINATION_TEST + "?a=1&b=2&c=3")

//调用params方法
Butterfly.of(this)
    .params(
        "x" to 1,
        "y" to true,
        "z" to "test value"
    )
    .navigate(Destinations.DESTINATION_TEST)

//调用navigate时传入参数
Butterfly.of(this)
    .navigate(
        Destinations.DESTINATION_TEST, 
        "a" to "1"
    )

//同时使用多种方式
Butterfly.of(this)
    .params(
        "x" to 1,
        "y" to true,
        "z" to "test value"
    )
    .navigate(
        Destinations.DESTINATION_TEST + "?a=1&b=2&c=3", 
        "d" to "4"
    )
```

> 以上几种方式的优先级为：navigate > route string > params，也就是说如果遇到同名的参数，
> 则通过navigate方法传递的参数会覆盖拼接路径字符串中的参数，拼接路径字符串中的参数又会覆盖通过params方法传递的参数。

传入的参数会打包进一个Bundle对象，并设置到启动Activity的Intent对象中，因此获取参数只需要对Activity的Intent进行解析即可。

```kotlin
@Destination(route=Destinations.DESTINATION_TEST)
class TestActivity : AppCompatActivity() {
    val a by lazy { intent.getStringExtra("a") ?: "" }
    val b by lazy { intent.getStringExtra("b") ?: "" }
    val c by lazy { intent.getStringExtra("c") ?: "" }
        //...
}
```

除了手动解析参数以外，还可以使用`Bracer`库来进行智能参数解析

```kotlin
@Destination(route=Destinations.DESTINATION_TEST)
class TestActivity : AppCompatActivity() {
    val a by params<String>()
    val b by params<String>()
    val c by params<String>()
}
```

> Bracer 使用方式详情见: Github 地址 [Bracer](https://github.com/ssseasonnn/Bracer)


## Activity Intent Flag设置

在导航Activity的过程中，可以通过`addFlag`方法添加额外的Intent Flag参数：

```kotlin
Butterfly.of(context)
    .addFlag(Intent.FLAG_ACTIVITY_EXCLUDE_FROM_RECENTS)
    .addFlag(Intent.FLAG_ACTIVITY_NO_HISTORY)  // 可多次调用设置多个Flag
    .navigate(Destinations.DESTINATION_TEST)
```

需要注意的是，Butterfly在导航时需要使用context参数，如果使用的是Application的Context作为参数对Activity进行导航，
则会自动添加以下Flag：`Intent.addFlags(FLAG_ACTIVITY_NEW_TASK)`，因此无需手动添加该Flag。


## Activity进入退出动画设置

在导航Activity的过程中，可以通过`enterAnim`和`exitAnim`方法添加Activity进入和退出的动画：

```kotlin
Butterfly.of(context)
    .enterAnim(R.anim.fade_in) // 淡入
    .exitAnim(R.anim.fade_out)  // 淡出
    .navigate(Destinations.DESTINATION_TEST)
```


## Activity回退及返回结果

使用Butterfly进行导航Activity之后，如需返回可以使用Activity的`finish`方法，或者使用Butterfly的`popBack`方法进行回退。

```kotlin
@Destination(route = Destinations.DESTINATION_TEST)
class TestActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
      
        binding.back.setOnClickListener {
            //直接finish当前页面
            finish()
            
            //使用popBack
            Butterfly.of(this).popBack()
        }
    }
}
```

如果Activity回退的时候需要携带返回值，使用`popBack`可以直接传入返回值，当然也可以使用Activity的`setResult`方法手动设置返回值。

```kotlin
@Destination(route = Destinations.DESTINATION_TEST)
class TestActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        
        binding.back.setOnClickListener {
            //使用popBack回退并返回值
            Butterfly.of(this).popBack("result" to "123")
        }
    }
}
```

返回结果会被封装为一个`Bundle`对象，通过解析Bundle即可获取返回结果：

```kotlin
Butterfly.of(context).navigate(Destinations.DESTINATION_TEST) { result ->
    if (result.isSuccess) {
        val bundle = result.getOrDefault(Bundle.EMPTY)
        val result by bundle.params<String>()
        println(result)
    }
}
```