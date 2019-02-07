## Capabilities
Currently, the following capabilities are in scope : 

| Moves| Details | Status |
| :---: | :--- | :--- |
| Linear moves| free move specifying a speed, optionally limiting to a distance | ✅ available |
| Constrained linear moves | same as above, following a compass direction, of aligning to a wall beside | ✅ available |
| Turn moves| turn on itself, or round an obstacle towards a specified heading | ✅ available |
| | All moves stop whenever an obstacle is detected in the direction of the move | ✅ available |


| Command & control| Details | Status |
| :---: | :--- | :--- |
| Web interface| interactively give any order and receive feedback | ✅ available |
| Script| all capabilities are scriptable | ✅ available |
| Pipe| all capabilities driven by third-party program | 🕓 planned|


| Location | Details | Status |
| :---: | :--- | :--- |
| Geographical heading| compass indicator | ✅ available |
| Rough location by wifi environment matching| learn and match Wifi environment with 2 - 3 meters precision | 🔧 available, need tuning |
| Map matching| refine location through map matching techniques | 🕓 planned|

| Sensors| Details | Status |
| :---: | :--- | :--- |
| Single distance | distance sensor on a turret, measures all distances within half a sphere| ✅ available |
| Distance scan | wipe horizontally or vertically the turret to get 180° distance measures | ✅ available |
| Obstacle and path detection | interpret distance scans to detect space for movement | 🔧 under development|
| Compass | geographical heading | ✅ available |
| WIFI | WIFI environment scan | ✅ available |


| Internals| Details | Status |
| :---: | :--- | :--- |
| Battery level | battery level indicator | ✅ available |
| Arduino memory | available memory indicator | ✅ available |
