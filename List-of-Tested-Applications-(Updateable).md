# List of Tested Applications (Updateable)

List of Applications that have been tested (i.e. completed) by Digger1955 with performance tweaks set to recommended values, which are specified in [Wiki](https://github.com/Digger1955/dxvk-sao/wiki/dxvk.conf-Options-Guide#performance-tweaks), if not specified otherwise. Application version and/or application engine are specified where possible.

## D3D8

|                **Application**                |       **App Ver.**           |    **App Engine**    |                                   **Notes**                                 |
| --------------------------------------------- | ---------------------------- | -------------------- | ----------------------------------------------------------------------------|
| WarCraft 3                                    | 1.26a                        |                      | Use `GCC` builds, if issues are observed on `MSVC` builds.                  |
| Command & Conquer: Generals                   | 1.09 - SteamDB 13685961      | SAGE                 |                                                                             |
| Command & Conquer: Generals - Zero Hour       | 1.05 - SteamDB 13685995      | SAGE                 |                                                                             |

## D3D9

|                **Application**                |       **App Ver.**           |    **App Engine**    |                                   **Notes**                                 |
| --------------------------------------------- | ---------------------------- | -------------------- | ----------------------------------------------------------------------------|
| Borderlands 2 - Remastered                    | 1.8.5 - SteamDB 3902911      | Unreal Engine 3      |                                                                             |
| Star Wars: Empire at War - Gold Pack          | SteamDB 15987880             | Alamo Game Engine    | Use `GCC` builds, if issues are observed on `MSVC` builds.                  |
| Heroes of Might and Magic V                   | 1.6                          | Silent Storm Engine  | Use `d3d9.maxAvailableMemory = 2048` to fix textures bug.                   |
| HoMM V: Hammers of Fate                       | 2.1                          | Silent Storm Engine  | Use `d3d9.maxAvailableMemory = 2048` to fix textures bug.                   |
| HoMM V: Tribes of the East                    | 3.1                          | Silent Storm Engine  | For Heroes 5.5 use DXVK x32 and `d3d9.maxAvailableMemory = 2048`            |
| Command & Conquer 3: Tiberium Wars            | 1.10 - SteamDB 13686146      | SAGE                 |                                                                             |
| Command & Conquer 3: Kane's Wrath             | 1.03 - SteamDB 13686210      | SAGE                 |                                                                             |
| Alpha Protocol                                | 1.1                          | Unreal Engine 3      |                                                                             |
| Titan Quest Anniversary Edition               | 2.10.6 - SteamDB 9739432     |                      | Doesn't have AF settings - use `d3d9.samplerAnisotropy` to set AF factor.   |
| Star Wars: Battlefront II (2005)              | 1.1                          | Zero Engine          | Doesn't have AF settings - use `d3d9.samplerAnisotropy` to set AF factor.   |
| S.T.A.L.K.E.R.: Anomaly                       | 1.5.2-x64-AVX                | Open X-Ray Engine    |                                                                             |
| Star Wars: The Old Republic                   | 7.9a                         | HeroEngine           |                                                                             |

## D3D10

|                **Application**                |       **App Ver.**           |    **App Engine**    |                                   **Notes**                                 |
| --------------------------------------------- | ---------------------------- | -------------------- | ----------------------------------------------------------------------------|
| Need for Speed: Most Wanted (2012)            | 1.5.0.0                      | Chameleon Engine     |                                                                             |

## D3D11

|                **Application**                |       **App Ver.**           |    **App Engine**    |                                   **Notes**                                 |
| --------------------------------------------- | ---------------------------- | -------------------- | ----------------------------------------------------------------------------|
| Dragon Quest XI S - Definitive Edition        | SteamDB 6291077              | Unreal Engine 4.18   |                                                                             |
| Ace Combat 7: Skies Unknown                   | SteamDB 9855922              | Unreal Engine 4.18   |                                                                             |
| StarCraft Remastered                          | 1.23.9.10756                 |                      |                                                                             |
| Act of Aggression                             | SteamDB 4170236              | IRISZOOM             |                                                                             |
| Dysmantle                                     | SteamDB 14715959             |                      |                                                                             |
| Need for Speed: Rivals                        | 1.4.0.0                      | Frostbite Engine 3   | Overuse Device-Local Host-Visible VRAM - `d3d11.cachedDynamicResources = a` |