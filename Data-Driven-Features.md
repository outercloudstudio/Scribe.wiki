## Particles
### Set Up The Files
To use a data driven particle you first create the texture and `.json` file in the resources folder under particles that references the texture. Next you will need to create a file with a name of `particle_identifier.json` where `particle_identifier` is the particle identifier not including the namespace inside a folder called `data_driven_particles` inside your resources folder. We'll leave this blank for now.

### Initialize Data Driven Features
In `onInitialize` of your mod class add the following code:

```
@Override
public void onInitialize() {
    Scribe.initializeDataDrivenFeatures();
		
    [...] //The rest of initialize
}
```

This will tell Scribe to listen for resource reloads and look for data driven particle files.

### Register The Particle
In `onInitializeClient` call `registerDataDrivenClientParticle` with the identifier you defined in the file name. That way Scribe knows which file to link up.

```
@Override
public void onInitializeClient() {
    Scribe.registerDataDrivenClientParticle(new Identifier(NAMESPACE, "test_particle"));
		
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

Tick is especially useful because you can register a particle tick function using `registerDataDrivenClientParticleTick` to do custom movements and effects.

## Animations
Setting up data driven animations is very similar to data driven particles. Create a `data_driven_animations` folder in your mod resources. Create a file name `animation_identifier.json` where `animation_identifier` is the identifier you wish the animation to have. In the animation json file replace the contents with the following json:

```
{
  "length": 5,
  "bones": {
    "body": {
      "translate": {
        "0.0": {
          "interpolation": "linear",
          "x": 0,
          "y": 0,
          "z": 0
        },
        "2.5": {
          "interpolation": "linear",
          "x": 0,
          "y": 16,
          "z": 0
        },
        "5": {
          "interpolation": "linear",
          "x": 0,
          "y": 0,
          "z": 0
        }
      }
    }
  }
}
```

### Initialize Data Driven Features
In `onInitialize` of your mod class add the following code:

```
@Override
public void onInitialize() {
    Scribe.initializeDataDrivenFeatures();
		
    [...] //The rest of initialize
}
```

### Use Data Driven Animations On A Model
In your in the `setAngles` method of your entity model add at the end `updateAnimation(entity.yourAnimationState, DataDrivenAnimation.getAnimation(identifier of the animation), animationProgress);`

### Supported Features
Data driven animations supports `translate`, `rotate`, and `scale`. It also supports the `linear` and `catmullrom` interpolation modes.