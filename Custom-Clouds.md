
Simple Clouds supports custom clouds using data/resource packs. This document is up-to-date with the 0.7+ versions of the mod.

> [!TIP]
> If you have any questions or need assistance, please join our [Discord](https://discord.gg/q4zwwBah3V) server.

> [!NOTE]
> Many parameters have units which are not in Minecraft blocks, but instead a scaled version of them. This is because a single cube in a cloud is 8x8x8 Minecraft blocks. This scaled version will be referred to as "cloud units." To convert cloud units to Minecraft blocks you simply need to multiply by 8, and to convert Minecraft blocks to cloud units, divide by 8.

# Data Driven Capabilities

## Prerequisites

There are a few prerequisites before you can begin to create and add your own cloud types.
- Familiarity with creating and editing [data/resource packs](https://minecraft.fandom.com/wiki/Data_pack)
- Knowledge of JSON syntax/formatting

Feel free to download this [example data pack](https://github.com/user-attachments/files/21323678/Example.Clouds.Datapack.zip) and use it as a starting point.

### Data packs vs. resource packs

Custom clouds can be loaded both in data packs and resource packs. However, clouds will be utilized differently depending on which one you use.

If you want your clouds to appear on dedicated servers with Simple Clouds installed and on singleplayer worlds, you will want to use data packs. **In this context, the mod loads cloud types from a data pack, and sends them to connected clients for rendering.**

However, if you want your clouds to appear on a client-side only context (i.e. when a user joins a multiplayer server that DOES NOT have Simple Clouds installed), then you will want to use a resource pack. The mod loads all cloud types from a resource pack directly on the client-side, no syncing is done with the server.

If you are making a mod and want to add custom cloud types, you can use built-in data generators to include your cloud types in both the data and assets (resource packs) directories for maximum compatibility (see "Modding" below).

If you are not making a mod but instead a standalone data/resource pack, choosing which one to use is important. If you are happening to make both a resource pack and a data pack, you can include your cloud types in both. **However, in most cases, adding your cloud types to a data pack is all that is really necessary,** as using a resource pack for a client-side only context will only be used when a user joins a multiplayer server that does not have Simple Clouds installed.

### What makes up clouds

In Simple Clouds, clouds are generated on the GPU using layers, or octaves, of simplex noise. The world is split up into a grid of noise values. Where a cell in the grid has a noise value that is positive, a cube is generated. Where a cell has a noise value that is negative, no cube is generated. When the entire grid has been evaluated, it creates a cloud mesh and gives the appearance of clouds. Each noise layer can be stretched in space, moved, offset, multiplied, etc. and each layer is added on to previous ones. This customization and stacking of layers enables unique shapes for your custom cloud type, which is stored in a cloud type JSON file, and shared with the GPU for generation in-game.

## Creating custom clouds

Simple Clouds has a built-in cloud editor that lets you customize each noise layer and other related settings. This editor can then export a JSON file you can use in your data/resource pack to load in-game as a custom cloud type.

To access the cloud editor (also called the cloud previewer,) navigate to the "Options" menu, press the blue "S" button, and click "Cloud Previewer" in the top left corner. 

<img width="1000" alt="cloud previewer" src="https://github.com/user-attachments/assets/24c6dd93-af6d-44d8-87c9-0d20e98e04da"/>

In the middle is a preview of what your custom cloud looks like. On the left is the noise layer editor. Edit each value in the provided edit boxes and see the cloud preview update in real time. You can also hover on the name of each parameter to see the range of acceptable values. Click and drag left and right on the parameter name to decrease or increase the value.

### Noise Layers

Each of these parameters affects the cloud mesh differently.
- ``Height`` changes the overall height of the noise layer in cloud units. Increasing this value will make the layer taller and effect more grid cells.
- ``Value Offset`` adds the specified constant value to all cells in the noise layer. Increasing this value makes individual "blobs" in the cloud larger and decreases the size of empty space between them.
- ``Scale X/Y/Z`` changes the scaling of the noise layer. Larger values makes the "blobs" larger and also increases empty space.
- ``Fade Distance`` adds a linear drop off at the bottom and top of the noise layer in cloud units, giving a more gradual cut off instead of a sharp one at these boundaries.
- ``Height Offset`` vertically shifts the entire noise layer in cloud units.
- ``Value Scale`` multiplies the specified constant value to all noise values in the noise layer. It is very similar to the ``Value Offset`` parameter, but behaves differently when combining multiple noise layers.

![cloud-previewer](https://github.com/user-attachments/assets/18d1c32c-87a7-40e5-a535-652716c5f969)

> [!IMPORTANT]
> If you see "Warning: Too many cubes" in the bottom right corner, you will have to adjust the noise layer(s) until this warning goes away. When this appears, the cloud mesh is overflowed with mesh data and cannot contain anymore, and will cause visual issues in-game.

By default, a single noise layer may not be enough. Additional noise layers can be added using the green + button on the bottom left, and the arrows can be used to navigate between them.

> [!TIP]
> Ultimately, it is a game of trial and error to see what you can come up with. 
>
> A general workflow may be to create a base layer with larger blobs, and then create additional layers to add details to those blobs. To add details, create new layers and set the value offset to 0, and adjust the value scale to make the details more prominent or not. You can use the scale options to increase/decrease the size of these details.

> [!TIP]
> You can load already existing cloud types to see how they are constructed, or build off of them. **You can also do this to save your cloud type as you are working on it and load it back later.** Click the "Load" button in the bottom right corner, and then select a cloud type to load. You can then navigate through the noise layers and take note of other settings. **Make sure you export any progress you may have made before you load any cloud types!**

### Other Parameters

On the right side of the cloud previewer are additional parameters.
- ``Weather Type`` sets the type of weather your cloud will generate. Options include ``THUNDERSTORM`` (thunder + rain), ``THUNDER`` (no rain), ``RAIN``, and ``NONE``.
- ``Storminess`` is a value between 0 and 1 that determines how dark your cloud appears. Cumulonimbus clouds use a value of 0.6, but clouds can be darker than that. Storminess will cause your clouds to render storm fog if it is low enough to the ground.
- ``Storm Start Level`` determines where vertically the dark storminess begins to fade away, in cloud units. As cloud gets taller, the storminess disappears, and ``Storm Fade Distance`` can be used to determine how quickly it dissipates (also in cloud units).-
 - ``Transparency Fade`` adds transparent cubes on the edges of clouds. Play with the value to get something you like (typically a decimal below 1), without getting the warning in the bottom right corner.

### Exporting

Once you are done creating your custom cloud type, you can export it using the "Export" button in the bottom right corner. Give your cloud type a name and press "Submit". This will create a JSON file in ``<instance>/simpleclouds/cloudtypes``.

### Renders

You can create image renders of cloud types by pressing CTRL + S while in the cloud previewer. This will create a static image of whatever cloud type is currently in the previewer in
  ``<instance>/simpleclouds/renders`` with a green background, which can be chroma keyed.

### Adding your Cloud Type to a Data/Resource Pack

Cloud type JSON files are stored in ``data/<namespace>/cloud_types`` for data packs or ``assets/<namespace>/cloud_types`` for resource packs. Copy and paste or move your exported cloud type JSON file to this directory. Reload your data pack or refresh resources (using F3+T) while in-game to load in your cloud type.

To tell if it works, open the cloud previewer, and press the "Load" button. You should see your custom cloud type in this list. Click it and press "Select" to see if it looks correct in the cloud previewer.

## Spawning Clouds and Cloud Regions (0.7+)

Creating a custom cloud type JSON isn't enough to make the cloud spawn in the world. In the 0.7 version of Simple Clouds, cloud spawning config JSONs are used to determine how clouds are spawned in the world. Currently, a cloud spawning config JSON applies to all dimensions that Simple Clouds is enabled in.

Clouds spawn in "cloud regions," which are circular or elliptical regions which shrink, expand, and move throughout the world. Cloud spawning config JSONs determine the initial starting conditions and boundaries for a newly created cloud region.

Unlike the cloud previewer there is no UI editor for these files, and so you must work with JSON files directly. Create a new JSON file with a base JSON object, and include the following (potentially optional) parameters:

> [!NOTE]
> Values labelled as "float provider" or "int provider" use built-in Minecraft random number providers, which are documented on the official Minecraft wiki:
> 
>  - https://minecraft.wiki/w/Configured_feature/float_provider
>  - https://minecraft.wiki/w/Configured_feature/int_provider
>  
>  See an example below to for common configurations in the mod.

- ``type`` (string): The ID of your cloud type, formatted as ``<namespace>:<cloud_type_id>``
- ``weight`` (integer): The larger the weight, the more likely your cloud type is to spawn relative to others. Cumulonimbus clouds are the rarest with a weight of 2, and cumulus clouds are one of the most common clouds, which have a weight of 12.
- ``speed`` (float provider): The maximum speed a cloud region can get to. This value is in cloud units per tick.
- ``radius`` (int provider): The maximum radius, in blocks, a cloud region can get to.
- ``exist_ticks`` (int provider): The amount of time, in ticks, the cloud region will last in the world for.
- ``grow_ticks`` (int provider): The amount of time, in ticks, it takes for a cloud region to reach its maximum radius.
- ``stretch_factor`` [Optional] (float provider): Stretches a cloud region, making it elliptical. This value scales the radius in a single axis, relative to the origin of the cloud region. A value of 0.5 makes the cloud region two times larger in a single axis, while 1 provides no stretch.
- ``moves_to_player`` [Optional] (boolean): Used by storms. Gives a chance for the cloud region to move towards a player instead of a random direction.
- ``order_weight`` (integer): This value influences how cloud regions overlap with each other. Higher values will make the cloud region overlap on top of other cloud types. In the base mod, order weight ranges from 400-1000. See below for more information.

### Order Weight

In the world, a position can only occupy a single type of cloud, and so cloud regions stack and overlap each other, but never occupy the same spot. Stormy clouds are at the top of this stack and appear on top of all other clouds types, and other clouds are at the bottom of this stack.

How this stack is ordered is determined by "order weight." This is an integer value given to a cloud region, where a higher value moves it higher in the stack, making it appear on top of other clouds, while a smaller value moves it lower in the stack, making it possible to become overlapped by other cloud types with higher order weights.

<img width="382" alt="overlapping clouds" src="https://github.com/user-attachments/assets/4f0b69a4-802c-49df-8d4e-dded65add6f5" />

*A debug view of cloud regions. The nimbostratus cloud (light blue) has a higher order weight, meaning it is higher in the stack and is appearing on top of other cloud regions.*

This is a list of order weights used by built-in cloud types. For custom cloud spawning configs, you can use values between or above/below these to influence how your cloud type overlaps with built-in ones.

| Cloud Type | Order Weight | Appears |
| - | - | - |
| Cumulonimbus | 1000 | On Top |
| Nimbostratus | 900 | |
| Stratus | 800 | |
| Stratocumulus | 700 | Middle |
| Cumulus | 600 | |
| Small Cumulus | 500 | |
| Itty Bitty | 400 | Below All|

### Example File

This is the cloud spawning config JSON used by Cumulonimbus clouds.

```json
{
	"type": "simpleclouds:cumulonimbus",
	"exist_ticks": {
		"type": "minecraft:uniform",
		"value": {
			"max_inclusive": 72000,
			"min_inclusive": 48000
		}
	},
	"grow_ticks": {
		"type": "minecraft:uniform",
		"value": {
			"max_inclusive": 10000,
			"min_inclusive": 6000
		}
	},
	"moves_to_player": true,
	"order_weight": 1000,
	"radius": {
		"type": "minecraft:uniform",
		"value": {
			"max_inclusive": 10000,
			"min_inclusive": 6000
		}
	},
	"speed": {
	"type": "minecraft:uniform",
		"value": {
			"max_exclusive": 0.07,
			"min_inclusive": 0.03
		}
	},
	"stretch_factor": {
		"type": "minecraft:uniform",
		"value": {
			"max_exclusive": 0.6,
			"min_inclusive": 0.3
		}
	},
	"weight": 2
}
```

### Adding to a Data/Resource Pack

Cloud spawning config JSON files are stored in `data/<namespace>/cloud_spawning` for data packs or `assets/<namespace>/cloud_spawning` for resource packs. Use ``/reload`` or F3+T (while in game) to load your spawning configs.


### Testing Your Custom Cloud Spawning Config

If your clouds are loaded in a resource pack, you can use ``/simpleclouds profiling generator <ticks>`` to simulate cloud generation for a specific length of time. This profiler gives various statistics on when and how clouds spawn and their average exist times, speeds, etc. Click on your custom cloud type to view statistics specifically related to that cloud type.

You can use this information to fine tune how often you want your cloud type to spawn, how long it exists/grows for, and how long it affects or is on top of players.

<img width="500" alt="profiler" src="https://github.com/user-attachments/assets/a2c7d09f-bebc-475b-b860-5783bdf68ccc" />
<img width="500" alt="profiler specific" src="https://github.com/user-attachments/assets/cf63f237-169b-45c7-b160-795a7ba55b20" />

There are various commands in-game you can also use to see how your cloud spawns without having to wait for it to spawn naturally. ``/simpleclouds spawn <cloud_type> <random/temperate/extreme>`` is a useful command which can spawn a cloud region with random parameters, with low-end values (temperate), and with extreme values (extreme). You can also use ``/simpleclouds clouds speed set <speed>`` to make clouds move faster or slower.

### General Tips

These are general guidelines which we have followed when developing the built-in clouds for Simple Clouds.

For storm clouds, it is best to make them move towards players, have a relatively large max radius, last long, grow relatively quickly, and have a slower speed compared to non-storm clouds. They should have large order weights so they overtake other non-storm clouds. Storm clouds should have lower weights so they don't spawn as often, as they will tend to last fairly long, and can be annoying for players if it is constantly raining/storming. Storm clouds will also be quite stretched, making them seem huge and giving them more of a "front" like behavior.

For non-storm clouds, they should have relatively quick max speeds, relatively large radiis, last shorter compared to storm clouds and have next to no stretch. Their order weights should be lower so they don't overtake storm clouds. They should typically not move towards players and instead move around randomly. These clouds should have higher weights so they spawn more frequently as they don't last quite as long.

### config.json

The config.json file, located in ``data/simpleclouds/cloud_spawning/config.json`` for data packs and ``assets/simpleclouds/cloud_spawning/config.json`` for resource packs, includes some general parameters for global cloud spawning which can be modified by including a config.json with the same path in your own data/resource pack.

By default, the file looks like this:

```json
{
  "max_formations": 5,
  "max_initial_formations": 3,
  "spawn_interval": {
    "type": "minecraft:biased_to_bottom",
    "value": {
      "max_inclusive": 12000,
      "min_inclusive": 2400
    }
  }
}
```

- ``max_formations`` (integer): The maximum amount of cloud regions that can be in a single area (around a player) at once. The maximum value is 8.
- ``max_initial_formations`` (integer): The maximum amount of cloud regions that can spawn in a single moment, typically when a world is loaded for the first time, or a new area is entered. The maximum value is 8.
- ``spawn_interval`` (int provider): The amount of ticks until another cloud region should attempt to spawn.

This config file applies globally to all dimensions Simple Clouds is enabled in.

# Modding

If you are building an addon mod for Simple Clouds, or using it as a required dependency, and want to add custom cloud types, you can use data providers to create and manage cloud type and cloud type spawning JSONs for you automatically.

## Prerequisites
- Java programming knowledge
- Knowledge on data providers
- Have Simple Clouds and its dependencies set up in your project. Refer to the API repo on how to include Simple Clouds in your project: https://github.com/nonamecrackers2/simple-clouds-api

## Cloud Types

Extend the ``CloudTypeProvider`` class and override ``addTypes``. In this method, call ``CloudTypeProvider#addType`` and pass in a configured ``CloudType``, like below:

```java
public class ExampleCloudTypeProvider extends CloudTypeProvider
{
	public ExampleCloudTypeProvider(PackOutput output)
	{
		super(ExampleMod.MODID, output); //Pass in your own mod ID
	}

	@Override
	protected void addTypes()
	{
		this.addType(example());
	}

	private static CloudType example()
	{
		// CloudType configuration for cumulonimbus
		var noise = new ModifiableLayeredNoise();
		var layer1 = new ModifiableNoiseSettings();
		layer1.setParam(AbstractNoiseSettings.Param.FADE_DISTANCE, 10.0F);
		layer1.setParam(AbstractNoiseSettings.Param.HEIGHT, 32.0F);
		layer1.setParam(AbstractNoiseSettings.Param.HEIGHT_OFFSET, 0.0F);
		layer1.setParam(AbstractNoiseSettings.Param.SCALE_X, 30.0F);
		layer1.setParam(AbstractNoiseSettings.Param.SCALE_Y, 30.0F);
		layer1.setParam(AbstractNoiseSettings.Param.SCALE_Z, 30.0F);
		layer1.setParam(AbstractNoiseSettings.Param.VALUE_OFFSET, 1.0F);
		layer1.setParam(AbstractNoiseSettings.Param.VALUE_SCALE, 1.0F);
		noise.addNoiseLayer(layer1);
		var layer2 = new ModifiableNoiseSettings();
		layer2.setParam(AbstractNoiseSettings.Param.FADE_DISTANCE, 32.0F);
		layer2.setParam(AbstractNoiseSettings.Param.HEIGHT, 256.0F);
		layer2.setParam(AbstractNoiseSettings.Param.HEIGHT_OFFSET, 0.0F);
		layer2.setParam(AbstractNoiseSettings.Param.SCALE_X, 400.0F);
		layer2.setParam(AbstractNoiseSettings.Param.SCALE_Y, 400.0F);
		layer2.setParam(AbstractNoiseSettings.Param.SCALE_Z, 400.0F);
		layer2.setParam(AbstractNoiseSettings.Param.VALUE_OFFSET, 0.0F);
		layer2.setParam(AbstractNoiseSettings.Param.VALUE_SCALE, 1.0F);
		noise.addNoiseLayer(layer2);
		var layer3 = new ModifiableNoiseSettings();
		layer3.setParam(AbstractNoiseSettings.Param.FADE_DISTANCE, 16.0F);
		layer3.setParam(AbstractNoiseSettings.Param.HEIGHT, 256.0F);
		layer3.setParam(AbstractNoiseSettings.Param.HEIGHT_OFFSET, 0.0F);
		layer3.setParam(AbstractNoiseSettings.Param.SCALE_X, 30.0F);
		layer3.setParam(AbstractNoiseSettings.Param.SCALE_Y, 30.0F);
		layer3.setParam(AbstractNoiseSettings.Param.SCALE_Z, 30.0F);
		layer3.setParam(AbstractNoiseSettings.Param.VALUE_OFFSET, 0.0F);
		layer3.setParam(AbstractNoiseSettings.Param.VALUE_SCALE, 0.1F);
		noise.addNoiseLayer(layer3);
		return new CloudType(SimpleCloudsMod.id("cumulonimbus"), WeatherType.THUNDERSTORM, 0.6F, 16.0F, 128.0F, 0.0F, noise);
	}
}
```

Register this provider with the ``run`` parameter set to ``true``:

```java
generator.addProvider(true, (DataProvider.Factory<ExampleCloudTypeProvider>)ExampleCloudTypeProvider::new);
```

When this provider runs, you should see JSON files for your cloud types in ``src/generated/resources/data/simpleclouds/cloud_types`` and ``src/generated/resources/assets/simpleclouds/cloud_types``

## Cloud Spawning

Extend the ``CloudSpawningConfigProvider`` class and override ``addEntries``, calling ``CloudSpawningConfigProvider#addEntry`` with a ``CloudSpawningConfig.Info`` object.

```java
public class ExampleCloudSpawningConfigProvider extends CloudSpawningConfigProvider
{
	public ExampleCloudSpawningConfigProvider(PackOutput output)
	{
		super(output);
	}

	@Override
	protected void addEntries()
	{
		// Cloud spawning configuration for cumulonimbus
		this.addEntry(new CloudSpawningConfig.Info(
				ResourceLocation.fromNamespaceAndPath(ExampleMod.MODID,  "cumulonimbus"), //Cloud Type ID
				Weight.of(2), // Weight
				UniformFloat.of(0.03F, 0.07F), // Speed
				UniformInt.of(6000, 10000), // Radius
				UniformInt.of(48000, 72000), // Exist Ticks
				UniformInt.of(1200, 2400), // Grow Ticks
				UniformFloat.of(0.3F, 0.6F), // Stretch Factor
				true, // Moves to Players
				1000) // Order Weight
		);
	}
}
```

Register this provider with the ``run`` parameter set to ``true``:

```java
generator.addProvider(true, (DataProvider.Factory<ExampleCloudSpawningConfigProvider>)ExampleCloudSpawningConfigProvide::new);
```

When this provider runs, you should see JSON files for your cloud spawning configs in ``src/generated/resources/data/simpleclouds/cloud_spawning`` and ``src/generated/resources/assets/simpleclouds/cloud_spawning``
