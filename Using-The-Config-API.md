## Setting Up The Config
To setup the config API you need to tell Scribe where the config file should be located.

```
@Override
public void onInitialize() {
    Scribe.loadConfig("config.json"); //Replace config.json with a name unique to your mod.
		
    [...] //The rest of initialize
}
```

Make sure to replace config.json with a unique name. For example, if my mod was called Scribe I would do `Scribe.loadConfig("scribe.json");`
The string here is a file path relative to the config folder of your Minecraft game. Scribe will automatically create the config if there is no config already or load one if a config already exists.

## Default Config Values
After loading your config there is no guarantee that the values that you want are there so you can set up default values to automatically add missing required values.

```
@Override
public void onInitialize() {
    Scribe.loadConfig("config.json");

    Scribe.config.setDefaultEmptyGroup("spawn_rates");
    Scribe.config.getGroup("spawn_rates").setDefault("cruncher", 1);
    Scribe.config.getGroup("spawn_rates").setDefault("turtle", 2);

    Scribe.config.setDefaultEmptyArray("bans");
    Scribe.config.getArray("bans").setDefault(0, "creeper");
    Scribe.config.betArray("bans").setDefault(1, "skeleton");

    [...] //The rest of initialize
}
```

In this case we are telling the config to
1. Create the object `spawn_rates` if it does not exist
2. Add the `cruncher` property to `spawn_rates` and default it to `1` if it does not exist
3. Add the `turtle` property to `spawn_rates` and default it to `2` if it does not exist
4. Create the array `bans` if it does not exists
5. Add `creeper` to the `bans` array at index 0 if it does not exist
6. Add `turtle` to the `bans` array at index 1 if it does not exist

By default the config file will look like this:

```
{
    "spawn_rates": {
        "cruncher": 1,
        "turtle": 2
    },
    "bans": [
        "creeper",
        "skeleton"
    ]
}
```

## Reading The Config
Let's say you have your config already set up with default values, you can read the config by calling `.get` and the type you are trying to get. For example if you wanted to get the `spawn_rates` group from the config you would call `Scribe.config.getGroup("spawn_rates")`. Then to read a value from the `spawn_rates` group you could run `Scribe.config.getGroup("spawn_rates").getNumber("cruncher")`. This would return `2`.

You can check if a group has a property by calling `.hasKey("property_name")`.

To get the type of a property you can call `.get("property_name").valueType`

## Updating The Config
After properly setting up the config and reading your desired values your code might want to edit the config. In order to do that you can run `.update("property_name", value)`. This will automatically save the update to the config file for future use. Arrays have a few more ways you can edit them like `Add` and `Insert`. You can check the length of an array by doing `array.length`.

In order to remove values you just call `.remove("property name")`

In all the cases where you call a function that takes in a property name you may pass in an index if the group is an array.