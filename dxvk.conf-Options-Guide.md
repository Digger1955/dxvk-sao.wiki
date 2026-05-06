# `dxvk.conf` Options Guide

This guide aims to highlight the most frequently needed and most useful options available for configuration in `dxvk.conf` to customize DXVK for the needs of a specific end user and to provide the recommendations to achieve the best possible performance without significantly reducing image quality. Both upstream DXVK and DXVK-SAO options are presented here. If the option is not mentioned in this guide, then usually there is no need to change it, but still all options and their respective descriptions are specified in `dxvk.conf`. DXVK HUD options are specified in [README.md](https://github.com/Digger1955/dxvk-sao).

## Quick Start Guide

DXVK-SAO does not need any manual configuration and by default, i.e. no user actions needed, configured as:

```
 dxvk.enableAsync = True
 dxvk.numCompilerThreads = 0
 dxvk.numAsyncThreads = 0
```

Default configuration aims to provide stable frametimes, input latency and image smoothness. Default configuration works better than upstream DXVK 1.10.3 and DXVK-Sarek.

More information on how to properly configure DXVK-SAO and tune it for user's system and use-case provided below.

## DXVK-SAO Options

### Async Options

#### `dxvk.enableAsync`

Originally started as hacky solution for shader compilation stutter in DXVK. Similar solution was later added to dxvk itself and promptly removed. This option allows to enable or disable that solution. Enabling this solution results in a lot less shader compilation stuttering by not blocking the main thread when compiling async pipelines and (not necessarily) miscellaneous graphical issues while shaders are compiling for the first time.

**Default** value: `dxvk.enableAsync = True`

Supported values: `True`, `False`

**Recommended** value: `dxvk.enableAsync = True`

#### `dxvk.numAsyncThreads`

Sets number of async compiler threads that will be used for shader compilation.

**Default** value: `dxvk.numAsyncThreads = 0`

Supported values:

 - 0 to use `(CPULogicalThreads - 2)` compiler threads

 - any positive number to enforce the thread count

**Recommended** value: `dxvk.numAsyncThreads = 0`

Default value provides the fastest shader compilation time and minimizes possible stutters. It already takes into account single, dual and triple core CPUs.

## Upstream DXVK Options

### Pipeline Compilation Options

#### `dxvk.numCompilerThreads`

Sets number of pipeline compiler threads that will be used for shader compilation.

**Default** value: `dxvk.numCompilerThreads = 0`

Supported values:

 - 0 to use `(CPULogicalThreads - 2)` compiler threads

 - any positive number to enforce the thread count

**Recommended** value: `dxvk.numCompilerThreads = 0`

Default value provides the fastest shader compilation time and minimizes possible stutters. It already takes into account single, dual and triple core CPUs.

### FPS Limiter Options

#### `dxgi.maxFrameRate`/`d3d9.maxFrameRate`

Enables frame rate limiter. The main purpose of this is to work around bugs in games that have physics or other simulation tied to their frame rate, but do not provide their own limiter.

Fps limiting is very helpful when used together with VRR to give the pacing enough space to not hit the v-sync buffering. For 240 Hz VRR, a limit of about 225 fps is recommended, and similarly for other refresh rates. Finding the best fps-limit for VRR will require some testing and also depends on the game and how much frametime variation it generates on the user's system. 

Fps limiting is also useful to improve consistency and/or to save power.

If setting an fps limit so low that it will bore your GPU, this may result in your driver's heuristic clocking down the GPU, which can cause the latency to quadruple if you are unlucky. So you may want to watch out for that and take appropriate measures if desired.

**Default** value: `dxgi.maxFrameRate = 0` (for D3D11/D3D10 applications) and `d3d9.maxFrameRate = 0` (for D3D9/D3D8 applications)

Supported values:

 -  0: Default behaviour. Always disables the limiter.

 -  n: Limit to n frames per second.

### Performance Tweaks

#### `d3d11.maxTessFactor`

Overrides the maximum allowed tessellation factor. This can be used to improve performance in titles which overuse tessellation.

**Default** value: `d3d11.maxTessFactor = 0`

Supported values: Any number between 8 and 64

**Recommended** value: `d3d11.maxTessFactor = 8`

Observations from Digger1955's own testing:

It is recommended to set `d3d11.maxTessFactor = 8`, to get the best performance/quality ratio, because there are many D3D11 applications that overuse tessellation. Most of them are NVIDIA-sponsored and using NVIDIA GameWorks. For example: Watch Dogs 2, Far Cry 4, Final Fantasy XV, etc.

#### `d3d11.relaxedBarriers`

Enables relaxed pipeline barriers around UAV writes.

Ignores write-after-write hazards in compute shaders, and all UAV hazards in graphics shaders. This may improve performance in some games, but may also introduce rendering issues. Please don't report bugs with the option enabled.

**Default** value: `d3d11.relaxedBarriers = False`

Supported values: `True`, `False`

**Recommended** value: `d3d11.relaxedBarriers = True`

It is a per-game performance tweak, that is recommended to try. For applications that have been tested by Digger1955 setting option `d3d11.relaxedBarriers = True` has improved GPU-bound performance without introducing any rendering issues. If this option is set for specific application in [config.cpp](https://github.com/doitsujin/dxvk/blob/master/src/util/config/config.cpp), **DO NOT** change its value.

#### `d3d11.ignoreGraphicsBarriers`

Ignores barriers around UAV writes from fragment shaders.

This may improve performance in some games, but may also introduce rendering issues. Please don't report bugs with the option enabled.

**Default** value: `d3d11.relaxedGraphicsBarriers = False`

Supported values: `True`, `False`

**Recommended** value: `d3d11.relaxedGraphicsBarriers = True`

It is a per-game performance tweak, that is recommended to try. For applications that have been tested by Digger1955 setting option `d3d11.relaxedGraphicsBarriers = True` has improved GPU-bound performance without introducing any rendering issues. If this option is set for specific application in [config.cpp](https://github.com/doitsujin/dxvk/blob/master/src/util/config/config.cpp), **DO NOT** change its value.

#### `d3d11.cachedDynamicResources`

Allocates dynamic resources with the given set of bind flags in cached system memory rather than uncached memory or host-visible VRAM, in order to allow fast readback from the CPU. This may reduce GPU-bound performance.

**Default** value: `d3d11.cachedDynamicResources = ""`

Supported values: Any combination of the following:
`v` - Vertex buffers
`i` - Index buffers
`c` - Constant buffers
`r` - Shader resources
`a` - All dynamic resources

**Recommended** value: Depends on end-user setup.

Observations from Digger1955's own testing:

`d3d11.cachedDynamicResources = a` when used as a per-game performance tweak may help to get higher application performance in overuse (oversubscription) situations of Device-Local, Host-Visible VRAM-heap (`Vidmem heap 2` in DXVK HUD on AMD GPUs when ReBAR/SAM disabled) or VRAM-limited situations by allocating approximately 100-300 MB of memory (the exact value may be larger and depends on application) from VRAM to RAM, in addition to its main purpose. Additional Info:
 - https://asawicki.info/news_1740_vulkan_memory_types_on_pc_and_how_to_use_them
 - https://gpuopen.com/learn/video-memory-profiling-wpa/

`d3d11.cachedDynamicResources = a` is universally beneficial for performance on ARM System-on-Chips (SoCs) (Qualcomm/MediaTek/Rockchip etc.) and theirs GPUs (Adreno/Mali/PowerVR etc.), due to their underlying architecture. If ARM SoC is used - `d3d11.cachedDynamicResources = a` is the recommended value. Additional Info:
 - [e3d3f69](https://github.com/doitsujin/dxvk/commit/e3d3f69fe3707a6c0b6886262d404f5af92b4b33) - [dxvk] Always re-route mapped allocations to cached memory on tilers
 - https://docs.vulkan.org/samples/latest/samples/performance/constant_data/README.html

`d3d11.cachedDynamicResources = a` is also beneficial for performance on External GPUs (eGPU). If eGPU is used - `d3d11.cachedDynamicResources = a` is the recommended value. Additional Info: 
 - https://github.com/doitsujin/dxvk/issues/3694 
 - https://github.com/ewagner12/all-ways-egpu/wiki/AMD-Performance-Fixes

If this option is set for specific application in [config.cpp](https://github.com/doitsujin/dxvk/blob/master/src/util/config/config.cpp), **DO NOT** change its value, unless you are using ARM SoC or External GPU (eGPU). 

#### `d3d11.samplerAnisotropy`/`d3d9.samplerAnisotropy`

Overrides anisotropic filtering (AF) for all samplers. Set this to a positive value to enable AF for all samplers in the game, or to 0 in order to disable AF entirely. Negative values will have no effect.

**Default** value: `d3d11.samplerAnisotropy = -1`/`d3d9.samplerAnisotropy = -1`

Supported values: Any number between 0 and 16

**Recommended** value: Do not set, if you have any other ways to configure AF. Forcing anisotropy is known to break passes that rely on bilinear filtering, or in other situations when an application relies on fine grained control over samplers.

Observations from Digger1955's own testing:

Forcing low AF factor or disabling AF can be used to improve performance in titles that have bugged AF implementation and/or do not provide ways for configuring AF.
Examples of applications with bugged AF implementatiton: [MechWarrior 5: Mercenaries](https://old.reddit.com/r/OutreachHPG/comments/ea4tf7/mechwarrior_5_anisotropy_quality_at_0x_big_fps/), [Tom Clancy's Ghost Recon Wildlands](https://old.reddit.com/r/GhostRecon/comments/ddjfzk/is_the_anisotropic_filtering_bugged/) [etc. Links](https://old.reddit.com/r/pcgaming/comments/b1denx/if_it_is_widely_known_that_anisotropic_filtering/).

Forcing high AF factor can be used to improve image quality in titles that do not provide settings for configuring AF.
Examples of applications without AF settings: Titan Quest Anniversary Edition, Star Wars: Battlefront II (2005).

Common recommendations are:

 - Set `d3d11.samplerAnisotropy = 4`/`d3d9.samplerAnisotropy = 4`, to get the best performance/quality ratio.
 - Set `d3d11.samplerAnisotropy = 16`/`d3d9.samplerAnisotropy = 16`, to get the best image quality.

#### `d3d11.invariantPosition`/`d3d9.invariantPosition`

Declares vertex positions as invariant in order to solve potential Z-fighting issues at a small performance cost.

**Default** values: `d3d11.invariantPosition = True`/`d3d9.invariantPosition = True`

Supported values: `True`, `False`

**Recommended** values: `d3d11.invariantPosition = False`/`d3d9.invariantPosition = False`

It is a per-game performance tweak, that is recommended to try. For applications that have been tested by Digger1955 setting option `d3d11.invariantPosition = False` (for D3D11/D3D10 applications) or `d3d9.invariantPosition = False` (for D3D9/D3D8 applications) has improved GPU-bound performance without introducing any rendering issues. If this option is set for specific application in [config.cpp](https://github.com/doitsujin/dxvk/blob/master/src/util/config/config.cpp), **DO NOT** change its value.

#### `d3d9.lenientClear`

Decides whether or not we fastpath clear anyway if we are close enough to clearing a full render target.

**Default** value: `d3d9.lenientClear = False`

Supported values: `True`, `False`

**Recommended** value: `d3d9.lenientClear = True`

It is a per-game performance tweak, that is recommended to try. For applications that have been tested by Digger1955 setting option `d3d9.lenientClear = True` (for D3D9/D3D8 applications) has improved GPU-bound performance without introducing any rendering issues. If this option is set for specific application in [config.cpp](https://github.com/doitsujin/dxvk/blob/master/src/util/config/config.cpp), **DO NOT** change its value.

#### `d3d9.floatEmulation`

Force toggle anything * 0 emulation. Setting it to `True` will use a faster but less accurate approach that works for most games.

**Default** value: `d3d9.floatEmulation = Auto`

Supported values:

 - `True`: Use a faster but less accurate approach. Good enough for most games

 - `False`: Disable float emulation completely

 - `Strict`: Use a slower but more correct approach. Necessary for some games

 - `Auto`: DXVK will pick automatically

**Recommended** value: `d3d9.floatEmulation = True`

It is a per-game performance tweak, that is recommended to try. For applications that have been tested by Digger1955 setting option `d3d9.floatEmulation = True` (for D3D9/D3D8 applications) has improved GPU-bound performance without introducing any rendering issues. If this option is set for specific application in [config.cpp](https://github.com/doitsujin/dxvk/blob/master/src/util/config/config.cpp), **DO NOT** change its value.

#### `d3d9.cachedDynamicBuffers`

Allocates dynamic resources in `D3DPOOL_DEFAULT` in cached system memory rather than uncached memory or host-visible VRAM, in order to allow fast readback from the CPU.
This may reduce GPU-bound performance.

**Default** value: `d3d9.cachedDynamicBuffers = False`

Supported values: `True`, `False`

**Recommended** value: Depends on end-user setup.

Observations from Digger1955's own testing:

`d3d9.cachedDynamicBuffers = True` when used as a per-game performance tweak may help to get higher application performance in overuse (oversubscription) situations of Device-Local, Host-Visible VRAM-heap (`Vidmem heap 2` in DXVK HUD on AMD GCN GPUs when ReBAR/SAM disabled) or VRAM-limited situations by allocating approximately 100-300 MB of memory (the exact value may be larger and depends on application) from VRAM to RAM, in addition to its main purpose. Additional Info:
 - https://asawicki.info/news_1740_vulkan_memory_types_on_pc_and_how_to_use_them
 - https://gpuopen.com/learn/video-memory-profiling-wpa/

`d3d9.cachedDynamicBuffers = True` is universally beneficial for performance on ARM System-on-Chips (SoCs) (Qualcomm/MediaTek/Rockchip etc.) and theirs GPUs (Adreno/Mali/PowerVR etc.), due to their underlying architecture. If ARM SoC is used - `d3d9.cachedDynamicBuffers = True` is the recommended value. Additional Info:
 - [e3d3f69](https://github.com/doitsujin/dxvk/commit/e3d3f69fe3707a6c0b6886262d404f5af92b4b33) - [dxvk] Always re-route mapped allocations to cached memory on tilers
 - https://docs.vulkan.org/samples/latest/samples/performance/constant_data/README.html

`d3d9.cachedDynamicBuffers = True` is also beneficial for performance on External GPUs (eGPU). If eGPU is used - `d3d9.cachedDynamicBuffers = True` is the recommended value. Additional Info: 
 - https://github.com/doitsujin/dxvk/issues/3694 
 - https://github.com/ewagner12/all-ways-egpu/wiki/AMD-Performance-Fixes

If this option is set for specific application in [config.cpp](https://github.com/doitsujin/dxvk/blob/master/src/util/config/config.cpp), **DO NOT** change its value, unless you are using ARM SoC or External GPU (eGPU). 