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
After loading your config there is no guarantee that the values that you want are there so you can set up default values to automatically add missing required values.

```
@Override
public void onInitialize() {
    Scribe.LoadConfig("config.json");

    Scribe.config.DefaultEmptyGroup("spawn_rates");
    Scribe.config.GetGroup("spawn_rates").Default("cruncher", 1);
    Scribe.config.GetGroup("spawn_rates").Default("turtle", 2);

    Scribe.config.DefaultEmptyArray("bans");
    Scribe.config.GetArray("bans").Default(0, "creeper");
    Scribe.config.GetArray("bans").Default(1, "skeleton");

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

## Updating The Config