Unity Tools has following name space category

## Rendering

### Camera

- Off Center Camera
- Light Camera
- MRT
- Frustum Gizmo
- Closest Hit from camera

### Depth

- Render to Depth Texture
- Render to Normal Texture

### Projection

- Unity/OpenGL Projection Matrix

### Shader

### Material

- Runtime Material

### Post Effect

- Post Effect Base
- Apply post effect to textures in disk
- Unity Blur Tool

### Texture Creation and Management

- RenderTexture/Texture Creation/Resize/Destory
- RunTime Texture Profile

### VolumeTexture

- Texture Viewer

### Texture Composit

- combines an array of texture into a big texture



## Common

### file read/write

- Text File
- Binary file
- Texture File

### Serializer

- GPU data
- CPU data
- XML
- json
- Texture to base64
- Protocol Buffer Serializer
- Real time Texture compress/decompress

### Configure

- Configure file saves/loads with xml format.
- Configure Data is class so that other class can edit its values directly.
- Configure Data will automatically update to new class, without losing data in file.
- There is a Configure GUI Tools to help draw configure value with OnGUI function.
- The order of loading configure file is following:
  - Configure class loads xml file from disk on its Awake function.
  - User calls RegisterOnConfigureChanged to add user defined handler for configure.
  - Configure class notify event OnConfigureChanged to all user defined handler on its Start function.
- So it is recommended that user register their handler on OnEnable, then let Configure class to notify user when configure file is ready, or is reloaded.
- Singleton and NoneMono Configure class work similar way, it is safe to use Singleton instance after Awake because Singleton configure has loaded it on its Awake function.
- [Here](https://github.com/vanish87/UnityTools/tree/master/UnityTools/Assets/Common/ConfigureExample) has an example of three types of configure files

1. MonoConfigure: The normal configure file from MonoBehaviour, which can have multiple copies.
   2. SingletonMonoConfigure: will have only one instance.
2. NoneMonoConfigure: will let user to create them manually.

- Next: [Configure Scene](https://github.com/vanish87/UnityTools/projects/2#card-26698851) [Congfiure Editor](https://github.com/vanish87/UnityTools/projects/2#card-26698792)

### GPU-CPU data transfer

- Async data request

- Async data writer

### resource management

### design pattern

- singleton
- mono
- system

- factory
- event

### state machine

### asset

- asset creation
- Pack struct to AssetBundle
- AssetBundle downloader

### process

- async function：在cloud的texture tool有例子

### command line

### Object Manager

- Object Tracker: Update a list of tracked objects based on list of input

### Jobs Queue

### Size Grid: Display grids for matching unity word with real world size

### Unit: Unity<=>Real World unit convert constant

### Area

### System

- Launcher that controllers order of init, deinit and reload

## Network

### TCP

- socket

### UDP

- socket
- Message Data Sync

### HTTP

- server

### Osc Tool

- sender tool

## Animation

### TimeLine



## GUITool：

### PerfsGUI

### ConfigureGUI

### GUIMenuGroup

## ComputeShader

### ComputeShader Parameter

### ComputeShader Serializer



## Math

### intersection,

### min distance

## Physics

### Kinetics Model



## Debug

### LogTool

## Editor

### Disable Edit in Inspector



## Algorithm

### kmeans

### sdf