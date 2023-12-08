* [Introduction](#Introduction)
* [Basic Usage](#Basic-Usage)
* [Parameter Transfer And Parsing](#Parameter-transfer-and-parsing)


## Introduction

Action is not a page, it is just an action that can be used to handle logic unrelated to the page.

The Action interface is defined as follows：

```kotlin
interface Action {
    fun doAction(context: Context, route: String, data: Bundle = Bundle())
}
```

## Basic Usage

Define a class and inherit the `Action` API, add the annotation `@Destination`, 
set the corresponding route path, and then call the `navigate` method and pass in the path of Action.

```kotlin
@Destination("test/action")
class TestAction : Action {
    override fun doAction(context: Context, route: String, data: Bundle) {
        Toast.makeText(context, "This is an Action", Toast.LENGTH_SHORT).show()
    }
}

//start Action
Butterfly.of(context).navigate("test/action")
```


## Parameter Transfer And Parsing

The parameter passing of Action is the same as other types of navigation. 
You can bring in additional parameters in the form of a splicing path, 
or manually pass in parameters by calling the `params` method.
Either pass parameters when calling the `navigate` method, 
or use a mixture of the above methods.

```kotlin
//Stitching path input parameters
Butterfly.of(this).navigate("test/action?a=1&b=2&c=3")

//Call the params method
Butterfly.of(this)
    .params(
        "x" to 1,
        "y" to true,
        "z" to "test value"
    )
    .navigate("test/action")

//Pass in parameters when calling navigate
Butterfly.of(this)
    .navigate(
        "test/action",
        "a" to "1"
    )

//Use multiple ways at the same time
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

> The priority of the above methods is: navigate > route string > params, 
> that is, if you encounter a parameter with the same name
> the parameters passed through the navigate method will override 
> the parameters in the stitching path string, 
> and the parameters in the stitching path string will 
> override the parameters passed through the params method.

The passed parameters are packaged into a Bundle object and passed to the `doAction` method of the Action interface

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