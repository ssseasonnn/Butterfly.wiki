* [Basic Usage](#Basic-Usage)
* [Parameter Transfer And Parsing](#Parameter-Transfer-And-Parsing)
* [Launch Mode Settings](#Launch-Mode-Settings)
* [Container Settings](#Container-Settings)
* [Enter And Exit Animation Settings](#Enter-And-Exit-Animation-Settings)
* [Returns And Returns Results](#Returns-And-Returns-Results)
* [Group Management](#Group-Management)


## Basic Usage

Add the `@Destination` annotation to the Fragment to be navigated, set the corresponding route path, and then call the `navigate` method and pass in the path of the destination.

```kotlin
//Define destination
@Destination(route = Destinations.DESTINATION_TEST)
class TestFragment : Fragment()

//Navigation
Butterfly.of(context).navigate(Destinations.DESTINATION_TEST)
```

> The route path can be any string constant, and usually we use a format such as `scheme://path/xxx` as the route address

## Parameter Transfer And Parsing

Fragment navigation supports a variety of parameter transfer methods. Additional parameters can be passed in the form of concatenation paths, or parameters can be manually passed in by calling the `params` method.
Either pass in parameters when calling the navigate method, or use a mixture of the above.

```kotlin
//Stitching path input parameters
Butterfly.of(this).navigate(Destinations.DESTINATION_TEST + "?a=1&b=2&c=3")

//Call the params method
Butterfly.of(this)
    .params(
        "x" to 1,
        "y" to true,
        "z" to "test value"
    )
    .navigate(Destinations.DESTINATION_TEST)

//Pass in parameters when calling navigate
Butterfly.of(this)
    .navigate(
        Destinations.DESTINATION_TEST,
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
        Destinations.DESTINATION_TEST + "?a=1&b=2&c=3",
        "d" to "4"
    )
```

> The priority of the above methods is: navigate > route string > params, that is, if you encounter parameters with the same name,
> parameters passed through the navigate method override parameters in the splice path string, which in turn override parameters passed through the params method.

The parameters passed in are packaged into a Bundle object and set to Fragment Arguments, so you only need to parse the Fragment Bundle object to get the parameters.

```kotlin
@Destination(route = Destinations.DESTINATION_TEST)
class TestFragment : Fragment() {
    val a by lazy { arguments?.getString("a") ?: "" }
    val b by lazy { arguments?.getString("b") ?: "" }
    val c by lazy { arguments?.getString("c") ?: "" }
    //...
}
```

In addition to parsing parameters manually, the `Bracer` library can also be used for intelligent parameter parsing.

```kotlin
@Destination(route = Destinations.DESTINATION_TEST)
class TestFragment : Fragment() {
    val a by params<String>()
    val b by params<String>()
    val c by params<String>()
}
```

> for more information on how to use Bracer, please see GitHub: [Bracer](https://github.com/ssseasonnn/Bracer).

## Launch Mode Settings

Butterfly also supports setting the startup mode of Fragment, which is launched in `standard` mode by default.
By calling the `singleTop` and `clearTop` methods, you can set the mode to reuse on the top of the stack or clear the top of the stack to start.

```kotlin
//Set to clearTop mode. If there is a Fragment of the target type in the current stack, all Fragment above the target will be cleared.
//Make sure the target Fragment is at the top of the stack, otherwise create a new Fragment stack
Butterfly.of(context)
    .clearTop()
    .navigate(Destinations.DESTINATION_TEST)

//Set to singleTop mode. If the target Fragment is already at the top of the stack, keep the target Fragment unchanged.
//Otherwise, create a new Fragment stack
Butterfly.of(context)
    .singleTop()
    .navigate(Destinations.DESTINATION_TEST)
```

In both startup modes, how do you update the parameters of the target Fragment if you reuse the target Fragment in the stack?

Butterfly provides an API for Fragment: `FragmentParamUpdatable`. Fragment can implement this API to receive the latest navigation parameters:

```kotlin
@Destination(FRAGMENT)
class TestFragment : Fragment(), FragmentParamUpdatable {
    val oldParam by params<String>()

    override fun onParamsUpdate(newParams: Bundle) {
        val newParam by newParams.params<String>()
        println(newParam)
    }
}
```

## Container Settings

Fragment navigation uses ContentView as a container by default, and can be set to a custom ViewGroup container by `container` method.

```kotlin
Butterfly.of(context)
    .container(R.id.container)  //Specify the ID of the container
    .container("container_tag") //Or specify the Tag of the container
    .navigate(Destinations.DESTINATION_TEST)
```

## Enter And Exit Animation Settings

In the process of navigating Fragment, you can add animations of Fragment entry and exit through the `enterAnim` and `exitAnim` methods:

```kotlin
Butterfly.of(context)
    .enterAnim(R.anim.fade_in) // fade in
    .exitAnim(R.anim.fade_out)  // fade out
    .navigate(Destinations.DESTINATION_TEST)
```

## Returns And Returns Results

After using Butterfly to navigate Fragment, if you need to return, you can use the `popBack` method to fallback.

If you need to bring the return value with Fragment when fallback, you can pass the return value directly using `popBack`.

```kotlin
@Destination(FRAGMENT)
class TestFragment : Fragment() {

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        binding.back.setOnClickListener {
            //pop back
            Butterfly.of(context).popBack()

            //pop back and return data
            Butterfly.of(context).popBack("result" to "123")
        }
    }
}
```

The returned result will be encapsulated as a `Bundle` object, and the returned result can be obtained by parsing the Bundle:

```kotlin
Butterfly.of(context).navigate(Destinations.DESTINATION_TEST) { result ->
    if (result.isSuccess) {
        val bundle = result.getOrDefault(Bundle.EMPTY)
        val result by bundle.params<String>()
        println(result)
    }
}
```

## Group Management

Butterfly not only supports the management of Fragment in the form of stacks, but also supports the management of Fragment in the form of Group groups, which is often used in home pages or Tab pages.

<p align="left">
	<img src="https://raw.githubusercontent.com/wiki/ssseasonnn/Butterfly/res/fg_home.png" width="100"  alt=""/>
	<img src="https://raw.githubusercontent.com/wiki/ssseasonnn/Butterfly/res/fg_dashboard.png" width="100"  alt=""/>
	<img src="https://raw.githubusercontent.com/wiki/ssseasonnn/Butterfly/res/fg_notification.png" width="100"  alt=""/>
</p>

```kotlin
@Destination(Destinations.Test)
class BottomNavigationActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val groupId = "test_group"
        binding.navView.setOnItemSelectedListener {
            when (it.itemId) {
                R.id.navigation_home -> {
                    Butterfly.of(this)
                        .container(R.id.container)
                        .group(groupId)
                        .navigate(Destinations.HOME)
                }

                R.id.navigation_dashboard -> {
                    Butterfly.of(this)
                        .container(R.id.container)
                        .group(groupId)
                        .navigate(Destinations.DASHBOARD)
                }

                R.id.navigation_notifications -> {
                    Butterfly.of(this)
                        .container(R.id.container)
                        .group(groupId)
                        .navigate(Destinations.NOTIFICATION)
                }
            }
        }
    }
}
```