## Available value annotations

All annotations contain a value called `header` It's responsible for displaying an extra `noData` button on top of the Actual `KeyboardPart` with the value of the annotation



### @StringValue

A List of strings displayed as buttons

```java 
@StringValue(
	key = "", // the key used in the @ValueCallback(valueKey)
    values = {}, // the list of strings to be displayed
    orientation = StringValue.Vertical, // set to Vertically/Horizontally display the strings
    header = "" // the header for the value (leave empty for no header)
)
```

![](https://raw.githubusercontent.com/MouamleH/tg-keyboard-generator/master/dist/images/stringValueCode.png)
![](https://raw.githubusercontent.com/MouamleH/tg-keyboard-generator/master/dist/images/stringValue.png)



### @IntValue

An integer value that can be incremented or decremented

```java
@IntValue(
	key = "", // the key used in the @ValueCallback(valueKey)
    increment = 1, // the amount to increment when pressing (+) default 1
    decrement = 1, // the amount to decrement when pressing (-) default 1
    header = "" // the header for the value (leave empty for no header)
)
```

![](https://raw.githubusercontent.com/MouamleH/tg-keyboard-generator/master/dist/images/intValueCode.png)
![](https://raw.githubusercontent.com/MouamleH/tg-keyboard-generator/master/dist/images/intValue.png)


### @ButtonValue

A simple button with a text and a callback value

```java
@ButtonValue(
	key = "", // the key used in the @ValueCallback(valueKey)
    text = "", // the text to be displayed on the button
    callbackText = "" // the callback text to be sent back
)
```

![](https://raw.githubusercontent.com/MouamleH/tg-keyboard-generator/master/dist/images/buttonValueCode.png)
![](https://raw.githubusercontent.com/MouamleH/tg-keyboard-generator/master/dist/images/buttonValue.png)


### @ButtonGroupValue

A group of buttons each one with It's own callback

```java
@ButtonGroupValue(
	key = "", // the key used in the @ValueCallback(valueKey)
    texts = {}, // a list of texts to be displayed
    callbacks = {}, // a list of callbacks to be sent back (an index of a value in the callbacks array must correspond to an index in the texts array )
    orientation = ButtonGroupValue.Vertical, // set to Vertically/Horizontally display the strings
    header = "", // the header for the value (leave empty for no header)
)
```

![](https://raw.githubusercontent.com/MouamleH/tg-keyboard-generator/master/dist/images/buttonGroupCode.png)
![](https://raw.githubusercontent.com/MouamleH/tg-keyboard-generator/master/dist/images/buttonGroup.png)


### @ListValue

This annotation is applied to a `java.util.List<mouamle.generator.classes.Button>` allowing for dynamically building the keyboard for statically building the list use `@ButtonGroupValue`

```java
@ListValue(
	key = "", // the key used in the @ValueCallback(valueKey)
    header = "", // the header for the value (leave empty for no header)
    orientation = ListValue.Vertical // set to Vertically/Horizontally display the strings
)
```

![](https://raw.githubusercontent.com/MouamleH/tg-keyboard-generator/master/dist/images/listValueCode.png)
![](https://raw.githubusercontent.com/MouamleH/tg-keyboard-generator/master/dist/images/listValue.png)


### @MapValue

If you don't like using `mouamle.generator.classes.Button` you can instead apply this to a `java.util.Map<Object, Object>`

```java
@MapValue(
	key = "", // the key used in the @ValueCallback(valueKey)
    header = "", // the header for the value (leave empty for no header)
    orientation = MapValue.Vertical // set to Vertically/Horizontally display the strings
)
```

![](https://raw.githubusercontent.com/MouamleH/tg-keyboard-generator/master/dist/images/mapValueCode.png)
![](https://raw.githubusercontent.com/MouamleH/tg-keyboard-generator/master/dist/images/mapValue.png)

