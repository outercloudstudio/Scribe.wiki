## Particles
### Set Up The Files
To use a data driven particle you first create the texture and `.json` file in the resources folder under particles that references the texture. Next you will need to create a file with a name of `particle_identifier.json` where `particle_identifier` is the particle identifier not including the namespace. We'll leave this blank for now.

### Initialize Data Driven Features
In `OnInitialize` of your mod class add the following code:

```
@Override
public void onInitialize() {
    InitializeDataDrivenFeatures();
		
    [...] //The rest of initialize
}
```

This will tell Scribe to listen for resource reloads and look for data driven particle files.