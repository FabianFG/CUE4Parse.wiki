# Introduction
File providers are essential components within CUE4Parse that facilitate convenient access to game directories, reading of archives and packages, and provide developers with a range of methods to efficiently manipulate and work with this data efficiently. CUE4Parse offers three built-in providers and two additional options for custom implementation.

### Default <sub>[🪲](https://github.com/FabianFG/CUE4Parse/blob/master/CUE4Parse/FileProvider/DefaultFileProvider.cs)</sub>
The default file provider is a pre-configured file provider designed for accessing archives within a local working directory.
```csharp
var provider = new DefaultFileProvider(
    directory: "D:\\Games\\XXXXXXX\\XXXXXXX\\Content\\Paks",
    searchOption: SearchOption.TopDirectoryOnly,
    isCaseInsensitive: true,
    versions: new VersionContainer(EGame.GAME_UE4_LATEST));
```
Additionally, you can specify multiple directories to include archives that may be remotely written in `%localappdata%` for example.
```csharp
var provider = new DefaultFileProvider(
    directory: new DirectoryInfo("D:\\Games\\XXXXXXX\\XXXXXXX\\Content\\Paks"),
    extraDirectories: new DirectoryInfo[]
    {
        new(Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData) + "\\XXXXXXX\\Saved\\Paks"),
        new(Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData) + "\\XXXXXXX\\Saved\\DisabledPaks")
    },
    searchOption: SearchOption.TopDirectoryOnly,
    isCaseInsensitive: true,
    versions: new VersionContainer(EGame.GAME_UE4_LATEST));
```

### Streamed <sub>[🪲](https://github.com/FabianFG/CUE4Parse/blob/master/CUE4Parse/FileProvider/StreamedFileProvider.cs)</sub>

### Apk <sub>[🪲](https://github.com/FabianFG/CUE4Parse/blob/master/CUE4Parse/FileProvider/ApkFileProvider.cs)</sub>

### Abstract <sub>[🪲](https://github.com/FabianFG/CUE4Parse/blob/master/CUE4Parse/FileProvider/Vfs/AbstractVfsFileProvider.cs)</sub>

### Interface <sub>[🪲](https://github.com/FabianFG/CUE4Parse/blob/master/CUE4Parse/FileProvider/IFileProvider.cs)</sub>


<sub>Please refer to the respective source code files linked above (🪲) for more detailed information and implementation specifics.</sub>