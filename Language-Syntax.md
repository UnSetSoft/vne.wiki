## Reserved characters

* `{}`: used to render a variable in the dialog box
* `:`: this indicates that it is a dialogue block.

## Create variable, Render variables in Text Dialogue and update

```plaintext
@var world = world # or "world"
@scene start
  Sayori: Hello {world}
  @setVar world = "Kuromi"
  Sayori: Hello {world}
```

> [!IMPORTANT] 
>Variables currently have no practical use, so it is difficult to use them nowadays. On the other hand, there are internal variables reservad by the engine. These start with “engine.*”

## Inside @scene Commands

* `@renameChar <key>`: Allows you to rename one character to another, however, this does not change the definition of the character but only adds a custom label. In other words it changes the visible name, just as no two character definitions can be the same, no two characters can have the same visible name.
* `@setVar <key> = <value>`: allows you to change the value of a variable
* `@bg <key>`: allows you to display a background in the game window
* `@show_sprite <key>`: allows you to display a sprite in the game window
* `@remove_sprite`: allows you to remove a sprite from the game window
* `@pass`: do nothing, prevent syntax error if `@scene <key>` is empty
* `@setCondtion <flag key> = <boolean>`: change a flag value
* `@if <conditional>`: If block, if the conditional is true, whatever is inside it will be executed.
* `@endif`: do nothing, closes the if block.

## Outside @scene commands

* `@scene <key>`: create a scenario
* `@char <key>`: Create a character, using the character's variable name it will be rendered and displayed on the screen. Optionally `@char` you can also pass a custom value `@char <key> = <value>` so you can use a custom name if you don't want to use the variable name.
* `@var <key> = <value>`: allows you to define a variable
* `@sprite <key> = <value>`: allows you to preload a sprite and store it in memory.
* `@background <key> = <value>`:  allows you to preload a background and store it in memory.
* `@conditional <key>`: Initialize a conditional flag as None. 
* `@import <script name>`: allow to import a script and its content. (the script.kag file has an `@scene start`, if you import a scene before it it will run that `@scene start`. Currently the engine does not have an @scene to start with so use the first one that exists.)

### Configuration commands

The configuration commands allow you to modify certain aspects of the game, such as the color of the text box, the game title, the version, etc. These commands must always be outside @scene for proper performance.

* `@game_title <string>`: Allows you to define the name that will be displayed in the title of the game window.
* `@game_icon <string>`: Allows you to customize the name of the icon displayed in the window and in the taskbar. By default the SDK will look for icon.png in the root of your project, next to the executable file. The name must not contain the file type, since the SDK adds it automatically.
* `@game_version <version>`: allows you to configure the version of the game, it must contain a valid versioning such as: 1.0.0 or 1.0.
* `@game_textbox_background_color <numbers>`: expects a space separated tuple in RGB format. example: `@game_textbox_background_color 0 0 0 128`.
* `@game_textbox_font_color <numbers>`: expects a space separated tuple in RGB format. example: `@game_textbox_background_color 250 250 250`.

### Commands not currently in use or do not currently have a form of use

* `@if/@endif`
* `@var`
* `@setVar`
* `@conditional`
* `@setCondtion`