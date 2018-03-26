# Creating your First GUI

GuiAPI uses a statically typed GUI builder. The encompassing function to create a GUI is `gui`, which takes the following arguments: 
```Kotlin
val myGui = gui(title: String, player: Player, size: Int) {}
```

Note that the size is already multiplied by 9 in order to be compatible with vanilla GUIs (i.e, a two-row GUI would have a size of 2 and not 18)

You can then define the two currently available GUI components, button() and box(). A button represents a single item in the GUI where a box represents an area with two corners filled with a given item. While both can have a click action attached, a button should be used for actual buttons as it is always laid over the box component. 

An example of a simple GUI with a single button in the center and a box on the top row:

```Kotlin
val myGui = gui("Example GUI", player, 3) {
    button(5, 2) {
        item(Material.DIRT) {
            name = "Hello World"
        }
    }
    box(1, 1, 9, 1) {
        item(Material.STAINED_GLASS_PANE) {
            color = DyeColor.RED
        }
    }
}
```

## Gui Actions

Every GuiComponent has the action() function to set an action. It takes one parameter, the player who pressed the button:
```Kotlin
button(1, 1) {
    item(Material.DIRT) {}
    onClick{ player ->
        player.sendMessage("Hello World")
    }
}
```

## Modifying the GUI

Note that every modification to the GUI is not automatically displayed. This is to optimize the number of requests sent to the player. You can make many changes at once, and only refresh the GUI afterwards instead of sending a request to the client for every modification. To refresh a GUI after making modifications, use the `GuiScreen#refresh()` function. 

```Kotlin
gui...
button(1, 1) {
    item(Material.DIRT) {}
    onClick {
        this@button.item.lore.add("Another String")
        this@GuiScreen.refresh()
    }
}
...
```
Every time the button is clicked, the button lore gets another string added to it.