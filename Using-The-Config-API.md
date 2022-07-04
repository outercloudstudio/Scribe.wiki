## Setting Up The Config
To setup the config API you need to tell Scribe where the config file should be located.

```
@Override
public void onInitialize() {
    Scribe.LoadConfig("config.json"); //Replace config.json with a name unique to your mod.
		
    [...] //The rest of initialize
}
```

Make sure to replace config.json with a unique name. For example, if my mod was called Scribe I would do `Scribe.LoadConfig("scribe.json");`
The string here is a file path relative to the config folder of your Minecraft game. Scribe will automatically create the config if there is no config already or load one if a config already exists.

## Default Config Values

## Reading The Config

## Updating The Config