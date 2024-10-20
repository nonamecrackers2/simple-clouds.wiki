For the 1.20.1 version of Simple Clouds, it is highly recommended to use  [Embeddium](https://modrinth.com/mod/embeddium)  for an extra performance boost. For 1.21+, please use  [Sodium](https://modrinth.com/mod/sodium).

## OptiFine

Please do not use OptiFine. OptiFine is NOT compatible, and compatibility will not be made to work with it. Please instead use Sodium/Embeddium and the various suite of mods offered that bring back OptiFine features.

## Shaders

Simple Clouds has very bare-bones compatibility with Oculus/Iris. While the clouds render with shaders enabled, please be aware they are not affected by effects implemented by shaders, such as custom lightning and shadows. Compatibility may be looked into for the future.

## [Distant Horizons](https://modrinth.com/mod/distanthorizons)

During private BETA testing, compatibility with Distant Horizons was something that was brought up and is definitely something I want to look into. Please be aware that current versions of the mod do not support Distant Horizons.

Please note that using Distant Horizons will cause normal vanilla clouds to disappear. You will have to turns cloud off in the options menu to fix this problem.

## GPUs

Since Simple Clouds uses compute shaders, your GPU must support OpenGL 4.3 or above. Most GPUs support 4.3 but it doesn’t necessarily mean it can run Simple Clouds efficiently.

If you’re having issues with Simple Clouds loading, please open an issue.

### Note for Intel® (U)HD Graphics users:

Intel® (U)HD Graphics chips may fail to load Simple Clouds due to (what I assume are) driver bugs. Older driver versions may work, but please be aware that performance may not be optimal.

### Note for Apple Mac users:

Some M1-M2 chips may not work since they don't support OpenGL 4.3+. Please see this issue for more information: https://github.com/nonamecrackers2/simple-clouds/issues/14