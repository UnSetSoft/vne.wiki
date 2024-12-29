# Quick start 
To start, download the latest available version of the [engine](https://github.com/Neyunse/vne/releases) and place it inside a folder with the name of your project, and finally run the executable. This will generate the necessary files for your project.

## Project Structure

```plaintext
├── vne.exe            # SDK / engine.
├── game/              # Folder for game files.
│   ├── assets/        # Contains game resources.
│   │   ├── bg/        # Background images.
│   │   └── sprites/   # Character images.
│   └── script.kag     # Main script file.
```

## How to Customize

1. **Edit `script.kag`**: Modify the script to add your own story.
2. **Add resources**: Place background images in `game/assets/bg` and sprites in `game/assets/sprites`.
3. **Run**: Rerun `vne.exe` to see the changes.

## Creating a game

```plaintext
@scene start
  : This is the beginning
  : And this is my future
```

This is a basic script that only includes text, to customize the dialogs edit the "script.kag" file that is located in the "game/" folder.

## Creating a character

```plaintext
@char Sayori
@scene start
  Sayori: This is the beginning
  Sayori: And this is my future
```

Creating a character is simple, you use `@char <key name>` to define it. And then use it, note that `<key name>` can use a short or long form of the name (without spaces), if you use a short `<key name>` you can apply a full name to it.

## Images
You can place as many images/textures as you want, however, you must take into account that depending on the type of the image you must define it with its type.

### Sprites

```plaintext
@char Sayori
@sprite sayori_normal = sayori_normal.png

@scene start
  @show_sprite sayuri_normal
  Sayori: This is the beginning
  Sayori: And this is my future
```

### Backgrounds

```plaintext
@char Sayori
@background park = park.jpg

@scene start
  @bg park
  Sayori: This is the beginning
  Sayori: And this is my future
```

If you want to hide/remove a specific Sprite you can use `@remove_sprit`, this command allows you to remove a Sprite that is being rendered in the window. `@remove_sprit` only works with sprites, the `@bg` works on an overwrite basis, that is, when another background is displayed it is overwritten by the new one.

### Modifiers

Modifiers allow you to modify a texture/sprite, this is useful if you want to modify its position.

#### Positions
You can position a sprite "left", "center" and "right".
```plaintext
@scene start
  @show_sprite sayuri_normal pos=left 
  : This is the beginning
  : And this is my future
```
### Script comments

the script file accepts comments, any comment you write will be excluded from the engine execution. So it will not be taken as a wrong syntax or a command, so you can use them freely. You can also use it to prevent commands, dialogs and textures from being executed.

```plaintext
# TODO: This is my comment for you!
@scene start
  # @show_sprite sayuri_normal pos=left this line is excluded
  : This is the beginning # TODO: Wow nice dialogue line!
  : And this is my future
```

### Ending the Game

each scene must have a close command, this prevents the game from continuing on to the next scene or interpreting that there are still dialogs to be rendered. 

```plaintext
@scene start
  : This is the beginning
  : And this is my future
  @endScene
```
### Scenes, change scenes and return

Scenes can be considered as a level or a label, the idea of using scene and not label is because it is taken as a “scenario”.

```plaintext
@scene start
  Sayuri: This is the beginning
  @change_scene end

  Sayuri: I returned to the beginning! Now I will finish my story
  @endScene

@scene end
  Sayuri: I’m at the end! Now I’ll return to the beginning
  @return
```

`@change_scene` allows you to change scenery, this is useful if you want to create different scenes.

As its name indicates, `@return` allows you to return to a specific place. In the case of the above example `@change_scene` is being invoked which causes the scene to change and since `@return` exists it allows to return to the main scene right after the scene change was performed. Since `@return` exists there is no need to use `@endScene` right after.

the name or `<key>` you use in `@scene` can be customized, the SDK currently uses hierarchies to load `@scene`. For example if there is a scene above `@scene start` it will run that scene, regardless of the name `@scene` contains, so you can rename it`@scene start` to your liking.

however, there can be no scenes with the same name. For this you must use `@scene end_a` or `@scene end_b`. 