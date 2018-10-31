# So you wanna write a plugin, huh?

Awesome, we're all excited to see what you write for RE:Minecraft, but first I should teach you how to actually *use* the API.

The API is similar to how the Bukkit API works, you `extend` your main class to `RePlugin`, and implement `SimpleListener` if you want to listen for events, and when you're ready to release it, you make a `plugin.yml` file.

# Setting up your IDE

First, download an `RE_Minecraft.jar` from the project's releases, preferably the latest version, and create a new project in IntelliJ.

Add the `RE_Minecraft.jar` to your project as a library (through intellij itself or a dependency manager, like gradle, whichever you prefer).

![IntelliJ Libraries](http://someonelove.me/content/ibOjrDpFizk_nicememe.v6OuzXxxhIbfeXNhKqT.png)

Next, create your package and your main class.

![IntelliJ project files](http://someonelove.me/content/icwVFN5bsjJ_nicememe.hqc3g23YFDHIc9ZCJhc.png)

Now, `extend` your Main class to `RePlugin`

![fjds](http://someonelove.me/content/iJ4Tt7Okkzi_nicememe.4g3tKhztBQdifaxVtoO.png)

And then implement the methods that it suggests you implement

![jflsdjf](http://someonelove.me/content/iksd4sz8Q58_nicememe.4eEFSZNXbE93PCgW0Ut.png)

Now, you can do as you wish within those functions. If you want to do events, `implement SimpleListener` and register it.

![sdlfjsdl](http://someonelove.me/content/iLJMGUxRWgO_nicememe.9cZ598bADSHD2Zl6J7P.png)

And, well, from there you can basically do whatever you want.

![feds](http://someonelove.me/content/iHbo9NHpysq_nicememe.B6lhut3DuVbjwDQboT3.png)

## Compiling

To compile, you need to include any _additional_ libraries you used in your project, and include a `plugin.yml` file.

```yml
name: "MySpecialPlugin"
description: "A special plugin <3333"
authors:
  - "Hausemaster"
version: "1.0" # version of ur plugin
mainClass: "com.example.reminecraft.Main" # CaSe SeNsItIvE
```

> Please note that all of these fields are REQUIRED!

After that, compile your plugin as usual, your Artifact window should look smth like this:

![doot](http://someonelove.me/content/iJLqzbpkCNd_nicememe.MWLP5pyo5eBtbzXSlZL.png)

> **tip**: Make sure that any third party libraries that aren't included in RE_Minecraft are extracted into the built jar!