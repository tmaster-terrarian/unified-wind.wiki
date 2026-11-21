> [!WARNING]
> Unified Wind is still in beta development, so API code *might* change over time. I will try my best to avoid breaking people's mods, but bear with me here for a little while!

## Setup
#### Add Unified Wind as an optional dependency
I do not currently have a Maven repository, so you will either have to add it from a local jar or from Modrinth's maven.

`build.gradle`
```gradle
compileOnly files("libs/unified_wind-${unified_wind_version}.jar")
```

`gradle.properties`
```properties
unified_wind_version=0.4.0
```

replace the version number with whatever the latest (or your preferred) version is.

## Receiving Wind
if you want your mod to be able to be *controlled by* Unified Wind, the implementation is fairly simple. (if you implement this in your mod, it saves me a LOT of pain compared to if I had made a mixin in Unified Wind to do the same thing!!)

let's say this example is in the `tick` function of a particle. to get a `WindData` instance, just call one of the functions directly from the `UnifiedWind` class:
```java
if(ModList.get().isLoaded("unified_wind"))
{
    // note: the functions that don't have a "level" argument are client-side only!!
    WindData data = UnifiedWind.getWind(x, y, z);
    this.xd = data.getX();
    this.zd = data.getZ();
}
```
this will make the custom particle follow the wind directly. you can extrapolate more complex behavior from here!

for particles *specifically*, Unified Wind has a handy function called `applyWindToParticle`, which takes a particle and a `forced` flag. if `forced` is set to `true`, the velocity will be *directly set* to the wind velocity, which works better for things like torch particles. if `forced` is set to `false`, the velocity will *ease towards* the wind velocity, which looks more natural for things like falling leaves.

## Providing Wind
> Wind drivers, and subsequently the ability for mods to provide their own wind behavior, were added in version `0.4.0`

if your goal is to *control* the wind in the game, you'll want a wind driver. Wind drivers have one function, which takes a `Level` and a position and returns an instance of `WindData`, which stores velocity information and provides different ways of obtaining the wind velocity.

wind driver behavior should be consistent across client **and** server, and preferably without need for synchronization (like using `level.getGameTime()` instead of using the system clock for noise sampling). strange behavior arises when the client and server have different wind drivers enabled, as anything server-side will be desynced from anything client-side, which ruins the whole point of unifying the wind in the first place!

example for a mod named "Awesome Wind Mod":
```java
package gay.unixgirl.awesome_wind_mod.compat.unified_wind;

import dev.bscit.unified_wind.api.WindData;
import dev.bscit.unified_wind.api.WindDriver;
import net.minecraft.core.BlockPos;
import net.minecraft.world.level.Level;
import org.joml.Vector3d;

public class AwesomeWindModDriver extends WindDriver
{
    @Override
    public WindData windAt(Level level, BlockPos pos, Vector3d subPos)
    {
        return new WindData(new Vector3d(1, 0, 1));
    }
}
```
the above example causes all mods affected by Unified Wind to follow a global, constant wind direction in the +X +Z direction, with a magnitude of ~1.41 meters per tick (`sqrt(1*1 + 0*0 + 1*1)` = `sqrt(2)` = `~1.41`)

the world's your oyster here, you can do nearly anything with the information available. see `api/DefaultWindDriver.java` for an advanced example.

from here, for now you'll need to either create an Issue, Pull Request, or contact me directly via email (bscit@unixgirl.gay) to get it working on this end. Eventually, I'd like to make wind drivers have their own registry which would remove the need for me to add support in update releases!

> [!NOTE]
> The `pos` argument is the *integer* position of the wind sample. To get a floating point position for better precision, the `subPos` argument acts as a ***sub-position of the BlockPos***, ie it will always be a position between (0.0, 0.0, 0.0) and (1.0, 1.0, 1.0), which can be added to the `pos` value like this: `Vector3d floatingPointPos = new Vector3d(pos.getX() + subPos.x, pos.getY() + subPos.y, pos.getZ() + subPos.z)`. The reason that it's implemented this way is because I wanted to make absolutely sure that it would properly calculate wind no matter how far the sample is from the world origin. (obligatory link to the IEEE 754 precision error wiki page here)