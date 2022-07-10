## Particles
### Set Up The Files
To use a data driven particle you first create the texture and `.json` file in the resources folder under particles that references the texture. Next you will need to create a file with a name of `particle_identifier.json` where `particle_identifier` is the particle identifier not including the namespace inside a folder called `data_driven_particle` inside your resources folder. We'll leave this blank for now.

### Initialize Data Driven Features
In `onInitialize` of your mod class add the following code:

```
@Override
public void onInitialize() {
    Scribe.InitializeDataDrivenFeatures();
		
    [...] //The rest of initialize
}
```

This will tell Scribe to listen for resource reloads and look for data driven particle files.

### Register The Particle
In `onInitializeClient` call `RegisterDataDrivenClientParticle` with the identifier you defined in the file name. That way Scribe knows which file to link up.

```
@Override
public void onInitializeClient() {
    Scribe.RegisterDataDrivenClientParticle(new Identifier(NAMESPACE, "test_particle"));
		
    [...] //The rest of initialize client
}
```

### Add Particle Data
In the data driven particle `.json` file you created, replace the contents with the following json:
```
{
    "scale": 0.5,
    "lifetime": 1,
    "alpha_over_lifetime: {
        "offset": 0,
        "factor": 0.5
    }
}
```

This will create a particle that fades out overtime.

The current supported components are:
* scale
* lifetime
* wander
* linear
* alpha_over_time
* scale_over_time
* physics
* acceleration_drag
* spawn_over_time
* spawn_over_distance
* tick

Tick is especially useful because you can register a particle tick function using `RegisterDataDrivenClientParticleTick` to do custom movements and effects.

## Animations