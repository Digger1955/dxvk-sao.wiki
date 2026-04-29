## DXVK-Sporif-Async-Optimized 1.11.1-1 (DXVK-SAO 1.11.1-1)

Based on DXVK-Sarek-Async 1.11.0 and commits from DXVK-Sarek 1.12.0.

It consists of:
 - DXVK-SAO-GCC-WinMacLinux-SSE2-O3-LTO 1.11.1-1
 - DXVK-SAO-GCC-WinMacLinux-SSE4.2-O3-LTO-GENERIC 1.11.1-1
 - DXVK-SAO-GCC-WinMacLinux-SSE4.2-O3-LTO-INTEL 1.11.1-1
 - DXVK-SAO-MSVC-Windows-SSE2-O1_Oi_Ob3-LTCG 1.11.1-1
 - DXVK-SAO-MSVC-Windows-AVX2-O1_Oi_Ob3-LTCG-AMD64 1.11.1-1
 - DXVK-SAO-MSVC-Windows-SSE4.2-O1_Oi_Ob3-LTCG-INTEL64 1.11.1-1
 - Source Code
 - dxvk.conf

First public release of DXVK-SAO.

**Known Issues:**

Due to an unknown issue in D3D9-part of DXVK-Sarek source code, that is present from DXVK-Sarek 1.10.4 to DXVK-Sarek 1.12.0, MSVC builds of DXVK-Sarek and DXVK-SAO in D3D8 games  and D3D9 games may exhibit graphical corruption (WarCraft 3 1.26a during loading screen, for example) or crash on loading screen (Star Wars Empire at War: Forces of Corruption, for example) on some GPUs/Drivers. If you are experiencing such issues - the solution is to use GCC builds.

**Release Notes:**

  - Backported build improvements from [DXVK-GPLALL](https://github.com/Digger1955/dxvk-gplasync-lowlatency/wiki/Detailed-Changelog). Author - [Digger1955](https://github.com/Digger1955/dxvk-sao/releases):
    - `GCC`: Added `-ffunction-sections`, `-fdata-sections`, `-Wl,--gc-sections` flags.
      - Has the same effect as `/Gw`, `/GF`, `/Gy`, `/OPT:REF,ICF` for `MSVC` - reduces DLLs size and potentially improves performance.
    - `GCC-SSE4.2-O3-LTO-INTEL`: Added `-mbmi`, `-mbmi2`, `-mmovbe` flags.
      - Allows compiler usage of BMI, BMI2 and MOVBE instructions, which improve CPU-bound performance. These instructions are non-AVX part of `x86-64-v3` set and do not change DXVK-GPLALL requirements specified in [Builds Reference Guide](https://github.com/Digger1955/dxvk-sao/wiki/Builds-Reference-Guide). 
        - **Note**: `MSVC-AVX2-O1_Oi_Ob3-LTCG-AMD64` build uses all of these instructions as a part of `/arch:AVX2`. `MSVC-SSE4.2-O1_Oi_Ob3-LTCG-INTEL64` build does not use these instructions, due to `/arch:SSE4.2`, and there is no way to specify usage of separate instruction in `MSVC` compiler.
    - `GCC-SSE4.2-O3-LTO-GENERIC`: Added `-mbmi`, `-mmovbe` flags.
      - Allows compiler usage of BMI and MOVBE instructions, which improve CPU-bound performance. These instructions are non-AVX part of `x86-64-v3` set and do not change DXVK-GPLALL requirements specified in [Builds Reference Guide](https://github.com/Digger1955/dxvk-sao/wiki/Builds-Reference-Guide). 
        - **Note**: `-mbmi2` flag is not used, in order to avoid performance regression on AMD CPUs up to and including Zen2, due to usage of BMI2 `PDEP/PEXT` instructions.
    - `MSVC`: Changed optimization level from `/O2` to `/O1` with `/Oi`.
      - CPU-bound performance improvements. For DXVK-type workloads (DirectX-to-Vulkan translation layer) on out-of-order CPUs (all x86-64 CPUs) fitting a code segment into the instruction cache is preffered to fastest code. Older CPUs with slower and smaller cache will see the most significant performance improvements.
        - **Note**: For `GCC`, change from `-O3` to `-Os` leads to compilation failure, probably due to alignment issues.
    - `GCC`: Added `-Wno-deprecated` flag to silence not very useful compilation warnings about `-mtune=x86-64` usage.
    - `MSVC`: Set `/Qpar-report:1` and `/Qvec-report:1` flags to decrease compilation logs size.
    - `MSVC` and `MSVC-AVX2-O1_Oi_Ob3-LTCG-AMD64`: Additions of default `MSVC` flags, in order to have an explicit way to change `MSVC` defaults - no functional changes.
    - `Clang`: Added `-fwhole-program-vtables` compiler flag.
      - Requires FullLTO, enables single-implementation devirtualization and virtual constant propagation, improves CPU-bound performance.
    - `GCC/MSVC/Clang`: Added explanatory comments to compiler optimization flags.

**List of ported and adapted DXVK-Sarek commits**:

[d000667](https://github.com/pythonlover02/DXVK-Sarek/commit/d000667ccb18a0a3abdf1eceb6461c2e18de33a9) - [dxvk] use the upstream fix instead of just removing D3DDEVINFO_RESOURCEMANAGER

[e4c2d7c](https://github.com/pythonlover02/DXVK-Sarek/commit/e4c2d7c2fd3c90230b7b91d8ca97370997380723) - [d3d8] Backport latest upstream d3d8 fixes (#20)

[831ce12](https://github.com/pythonlover02/DXVK-Sarek/commit/831ce127366ce1ed7ed1bb031593c440b363ebd9) - [d3d9] Disable instancing for non-indexed draws

[74447dc](https://github.com/pythonlover02/DXVK-Sarek/commit/74447dc5653946890bf2c313aa4df39a74e8d740) - [d3d9] use drawInfo.vertexCount instead of vertexCount

[2378ff6](https://github.com/pythonlover02/DXVK-Sarek/commit/2378ff60bdc46b56334061529940a9470100df15) - [dxvk] Keep more empty system memory chunks alive

[eb07917](https://github.com/pythonlover02/DXVK-Sarek/commit/eb07917c0c6ce712f3577947a22df637dbc2983a) - [d3d11] Shared texture flags handling fixes

[444cca8](https://github.com/pythonlover02/DXVK-Sarek/commit/444cca85220452ac1343b46b1efcbbcd30b1e0d5) - [d3d9] Clamp stage and type in [G,S]etTextureStageState

[9d176f0](https://github.com/pythonlover02/DXVK-Sarek/commit/9d176f08a9da5c2a43ea2dec43adceff44533a78) - [d3d9] Avoid depth degenerate viewports

[3e0fa73](https://github.com/pythonlover02/DXVK-Sarek/commit/3e0fa73b6b219ac92639e2f7753460749c05bc12) - [d3d9] Saturate viewport depth range

[57d6f7f](https://github.com/pythonlover02/DXVK-Sarek/commit/57d6f7f79aa429f4220a9fc08ab101168cc70ebd) - [d3d9] Only apply viewport zBias if minZ is below 0.5

[30466f8](https://github.com/pythonlover02/DXVK-Sarek/commit/30466f805bbdf5e339ddd84897a94b27bde80352) - [dxvk] Fix xfb counter buffer draw tracking

[efc1047](https://github.com/pythonlover02/DXVK-Sarek/commit/efc104793434d2f67cc9b5b9956309545d6e2cdf) - [dxso] Don't assume 32 registers

[64524d9](https://github.com/pythonlover02/DXVK-Sarek/commit/64524d937ffbf9e0b45db6ef71684f1a8b764534) - [dxbc] Fix Mali GPU black screen caused by unbound texture optimization

[b28b9f2](https://github.com/pythonlover02/DXVK-Sarek/commit/b28b9f238dba80a59e2c732965f3e5791396a675) - [util] rewrite the thread wrapper again

[0ed0055](https://github.com/pythonlover02/DXVK-Sarek/commit/0ed00559ddaf3557967d381b1bb9be487100589c) - [d3d9/11] make more features optional on the project

[daf7333](https://github.com/pythonlover02/DXVK-Sarek/commit/daf733380aef22c99a5abf8f04f3e0cdc482db77) - [d3d9] Return empty buffer slice for out-of-bounds offsets

[cd91205](https://github.com/pythonlover02/DXVK-Sarek/commit/cd9120580b40ff969732b9e1e87cbb4ad3c5c098) - [d3d9] Fix off-by-one when copying shader defined constants

[3f5b4ee](https://github.com/pythonlover02/DXVK-Sarek/commit/3f5b4ee1713fae7b3248d017355bfae7daeaae1f) - [dxso] Clamp Exp when fast float emulation is enabled

[888d83b](https://github.com/pythonlover02/DXVK-Sarek/commit/888d83bce73c901f586f24934cbf366c4e4b85e0) - [d3d9] Fail GetRTData if src and dst have mismatching sizes

[c322286](https://github.com/pythonlover02/DXVK-Sarek/commit/c322286f32db22385b8201de054cf3bfc3198b0c) - [d3d9] Only upload mip 0 of managed automipgen textures

[b166040](https://github.com/pythonlover02/DXVK-Sarek/commit/b16604067026b843198d4d07f300c1a68f6fecc5) - [d3d9] Only set initial NeedsUpload for D3DPOOL_MANAGED textures

[c9ef6e6](https://github.com/pythonlover02/DXVK-Sarek/commit/c9ef6e6adf5ae0eb0ec953b0c560f827a5c2dc50) - [d3d9] Only enable ATOC when rendering to MS RT

[acf32a0](https://github.com/pythonlover02/DXVK-Sarek/commit/acf32a0db23dbae9d9b09960cfe01d263b31056b) - [d3d9] Do not support cube textures with depth formats

[46d4241](https://github.com/pythonlover02/DXVK-Sarek/commit/46d4241286345caa14955992301730068b231323) - [dxgi] unchain DxgiSwapChain::Present1 and Present

[5687cdd](https://github.com/pythonlover02/DXVK-Sarek/commit/5687cdde87a601627b2ea8e635c102609651da13) - [dxgi] unchain DxgiFactory::CreateSwapChain and CreateSwapChainForHwnd

[7bfeb96](https://github.com/pythonlover02/DXVK-Sarek/commit/7bfeb96b87a8e1a7003495c9b774b64627189813) - [d3d11] Fix error return on MAP_WRITE_NO_OVERWRITE on deferred context

[9632e33](https://github.com/pythonlover02/DXVK-Sarek/commit/9632e3303c9089030a7dee4ede496a1811d971db) - [d3d11] Do not touch row/depth pitch on failed map

[e724fb2](https://github.com/pythonlover02/DXVK-Sarek/commit/e724fb2f1e32b032a8ebc0eb532a6e45cd200c4f) - [d3d11] Fix MiscFlags check in GetDescFromResource

[20f5880](https://github.com/pythonlover02/DXVK-Sarek/commit/20f58803a4e4248dc42835bc32b4d21fb733f73d) - [d3d9] Don't clear mipGenBit if texture is bound as attachment

[8cb6fc1](https://github.com/pythonlover02/DXVK-Sarek/commit/8cb6fc125bb38d941c975f26cdf9122916e5b8d6) - [d3d8/9] Backport upstream fixes and optimizations

[eeb773d](https://github.com/pythonlover02/DXVK-Sarek/commit/eeb773d14feba62cfc6ca463f33bb5e5824d7cba) - [d3d9] Fix recording MultiplyTransform

[c0e89bc](https://github.com/pythonlover02/DXVK-Sarek/pull/33/commits/c0e89bcead3a8ca6d06a2b34277bbb252eb8ec52) - Fix color error on Windows

[04eca1c](https://github.com/pythonlover02/DXVK-Sarek/commit/04eca1cbd6461e11abda0f9676eaf78600fce1d0?w=1) - [dxvk] Fix isoline tessellation enum order

[fb38c3b](https://github.com/pythonlover02/DXVK-Sarek/commit/fb38c3b4813d799a1549b46793a3a798f9ffc3ea?w=1) - dxbc: disable clip/cull builtins when Vulkan features are off - Gate clip/cull distance builtins on Vulkan feature support

[db7d2b5](https://github.com/pythonlover02/DXVK-Sarek/commit/db7d2b503fe8ec108127fc3e1c78530f63205117?w=1) - d3d9: gate clip distance emission on Vulkan feature support - Gate clip/cull distance builtins on Vulkan feature support

## DXVK-Sarek-Async-Optimized 1.11.0-2 (DXVK-SAO 1.11.0-2)

Based on DXVK-Sarek-Async 1.11.0.

It consists of:
 - DXVK-SAO-GCC-WinMacLinux-SSE2-O3-LTO 1.11.0-2
 - DXVK-SAO-GCC-WinMacLinux-SSE4.2-O3-LTO-GENERIC 1.11.0-2
 - DXVK-SAO-GCC-WinMacLinux-SSE4.2-O3-LTO-INTEL 1.11.0-2
 - DXVK-SAO-MSVC-Windows-SSE2-O2-LTCG 1.11.0-2
 - DXVK-SAO-MSVC-Windows-AVX2-O2-LTCG-AMD64 1.11.0-2
 - DXVK-SAO-MSVC-Windows-SSE4.2-O2-LTCG-INTEL64 1.11.0-2
 - Source Code
 - dxvk.conf

**Known Issues:**

Due to an unknown issue in D3D9-part of DXVK-Sarek source code, that is present from DXVK-Sarek 1.10.4 to DXVK-Sarek 1.12.0, MSVC builds of DXVK-Sarek and DXVK-SAO in D3D8 games  and D3D9 games may exhibit graphical corruption (WarCraft 3 1.26a during loading screen, for example) or crash on loading screen (Star Wars Empire at War: Forces of Corruption, for example) on some GPUs/Drivers. If you are experiencing such issues - the solution is to use GCC builds.

**Release Notes:**

- Backported global `dxvk.conf` feature from [DXVK-GPLALL](https://github.com/Digger1955/dxvk-gplasync-lowlatency/wiki/Detailed-Changelog). Author - [Digger1955](https://github.com/Digger1955/dxvk-sao/releases)
  - Implemented default location for global DXVK configuration file (`dxvk.conf`) on Windows, Linux and MacOS. Author - [Ph42oN](https://gitlab.com/Ph42oN/dxvk-gplasync/)

## DXVK-Sarek-Async-Optimized 1.11.0-1 (DXVK-SAO 1.11.0-1)

Based on DXVK-Sarek-Async 1.11.0.

It consists of:
 - DXVK-SAO-GCC-WinMacLinux-SSE2-O3-LTO 1.11.0-1
 - DXVK-SAO-GCC-WinMacLinux-SSE4.2-O3-LTO-GENERIC 1.11.0-1
 - DXVK-SAO-GCC-WinMacLinux-SSE4.2-O3-LTO-INTEL 1.11.0-1
 - DXVK-SAO-MSVC-Windows-SSE2-O2-LTCG 1.11.0-1
 - DXVK-SAO-MSVC-Windows-AVX2-O2-LTCG-AMD64 1.11.0-1
 - DXVK-SAO-MSVC-Windows-SSE4.2-O2-LTCG-INTEL64 1.11.0-1
 - Source Code
 - dxvk.conf

**Known Issues:**

Due to an unknown issue in D3D9-part of DXVK-Sarek source code, that is present from DXVK-Sarek 1.10.4 to DXVK-Sarek 1.12.0, MSVC builds of DXVK-Sarek and DXVK-SAO in D3D8 games  and D3D9 games may exhibit graphical corruption (WarCraft 3 1.26a during loading screen, for example) or crash on loading screen (Star Wars Empire at War: Forces of Corruption, for example) on some GPUs/Drivers. If you are experiencing such issues - the solution is to use GCC builds.

**Release Notes:**

Inital Release. Backported enhancements from [DXVK-GPLALL](https://github.com/Digger1955/dxvk-gplasync-lowlatency/releases).

- Backported and adapted `meson.build` from [DXVK-GPLALL](https://github.com/Digger1955/dxvk-gplasync-lowlatency/wiki/Detailed-Changelog). Author - [Digger1955](https://github.com/Digger1955/dxvk-sao/releases)
  - All build optimizations for both GCC and MSVC are backported. [Builds Reference Guide](https://github.com/Digger1955/dxvk-gplasync-lowlatency/wiki/Builds-Reference-Guide)

- Lowered number of required draw calls for render target, after which asynchronous pipeline compilation for corresponding shader will be enabled, which leads to lower peak CPU load during shader compilation process, which leads to less stutters in both amount and longevity. Author - [Digger1955](https://github.com/Digger1955/dxvk-sao/releases), scientific info - [Britt Yazel](https://gitlab.com/Ph42oN/dxvk-gplasync/-/merge_requests/12#note_2632543876)
  - Based on tests results `m_rtBindingFrameCount` was changed from `m_rtBindingFrameCount >= 5` to `m_rtBindingFrameCount >= 2`.
    - Note: Async graphical side effects are lessened, because of more shaders getting to use higher priority asynchronous pipeline compilation. 
    - Note_2: This change disabled `ASYNC_DRAW_CALL_THRESHOLD`.

- Changed default number of used CPU logical threads from all to `(CPULogicalThreads - 2)`. Author - [Digger1955](https://github.com/Digger1955/dxvk-sao/releases)
  - _Reason:_ It leads to less stuttering when compiling shaders while playing, in comparison to using all CPU logical threads.

- Added fork tag to HUD and log. Author - [Digger1955](https://github.com/Digger1955/dxvk-sao/releases)
  - `version` and log files now show `DXVK-SAO` on `SSE2` builds, `DXVK-SAO-AMD` on `AMD/GENERIC` builds, `DXVK-SAO-INTEL` on `INTEL` builds.

- `devinfo` now shows Device Name, Vulkan Headers version - `VLK:` and Vulkan Driver version - `VLK Drv:`. Author - [Digger1955](https://github.com/Digger1955/dxvk-sao/releases)