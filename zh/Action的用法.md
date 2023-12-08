* [Action介绍](#Action介绍)
* [基本用法](#基本用法)
* [Action参数传递和解析](#Action参数传递和解析)


## Action介绍

Action不是页面，只是一个动作，可以用来处理一些与页面无关的逻辑。

Action接口定义如下：

```kotlin
interface Action {
    fun doAction(context: Context, route: String, data: Bundle = Bundle())
}
```

## 基本用法

定义一个类并继承`Action`接口，同时添加`@Destination`注解，并设置对应的route路径，然后调用`navigate`方法并传入Action的路径即可。

```kotlin
@Destination("test/action")
class TestAction : Action {
    override fun doAction(context: Context, route: String, data: Bundle) {
        Toast.makeText(context, "This is an Action", Toast.LENGTH_SHORT).show()
    }
}

//启动Action
Butterfly.of(context).navigate("test/action")
```


## Action参数传递和解析

Action的参数传递和其他类型导航相同，可通过拼接路径的形式带入额外的参数，或者通过调用`params`方法手动传入参数，
或者在调用`navigate`方法时传入参数，或者混合使用以上几种方式。

```kotlin
//拼接路径带入参数
Butterfly.of(this).navigate("test/action?a=1&b=2&c=3")

//调用params方法
Butterfly.of(this)
    .params(
        "x" to 1,
        "y" to true,
        "z" to "test value"
    )
    .navigate("test/action")

//调用navigate时传入参数
Butterfly.of(this)
    .navigate(
        "test/action",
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
       "test/action?a=1&b=2&c=3",
        "d" to "4"
    )
```

> 以上几种方式的优先级为：navigate > route string > params，也就是说如果遇到同名的参数，
> 则通过navigate方法传递的参数会覆盖拼接路径字符串中的参数，拼接路径字符串中的参数又会覆盖通过params方法传递的参数。

传入的参数会打包进一个Bundle对象，传递给Action接口的`doAction`方法

```kotlin
@Destination("test/action")
class TestAction : Action {
    override fun doAction(context: Context, route: String, data: Bundle) {
        val a by data.params<String>()
        val b by data.params<String>()
        val c by data.params<String>()
    }
}
```