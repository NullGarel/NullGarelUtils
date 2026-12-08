# NullGarel.Util

Godot 4 (C# / .NET 8) utility library: component system, state machine, `DictPack`, save IO, logger, name generator and misc helpers.

Namespace root: `NullGarel.Util`. Targets Godot **4.7.x** by default (see `Godot.NET.Sdk/4.7.2` in the csproj).
Change that version to match your Godot editor's major.minor.

## Build the DLL

```bash
dotnet build src/NullGarel.Util -c Release
# -> src/NullGarel.Util/bin/Release/net8.0/NullGarel.Util.dll (+ .xml docs)

# optional NuGet package
dotnet pack src/NullGarel.Util -c Release -o out
```

## Use as a DLL

In the consuming project's `.csproj`:

```xml
<ItemGroup>
  <Reference Include="NullGarel.Util">
    <HintPath>libs/NullGarel.Util.dll</HintPath>
  </Reference>
  <!-- the DLL's own dependencies are not copied automatically with a plain Reference -->
  <PackageReference Include="MessagePack" Version="3.1.3" />
  <PackageReference Include="MessagePackGodot" Version="1.0.2" />
</ItemGroup>
```

Or install the `.nupkg` from a local feed (`dotnet nuget add source ./out`, then `dotnet add package NullGarel.Util`),
which pulls dependencies in automatically.

## Use as a git submodule

```bash
git submodule add <repo-url> addons/NullGarel.Util
git submodule update --init --recursive
```

### Option A - project reference (compiled as a separate assembly)

```xml
<ItemGroup>
  <!-- Godot's default csproj globs every **/*.cs, so keep the submodule's sources out of YOUR assembly -->
  <Compile Remove="addons/NullGarel.Util/**" />
  <ProjectReference Include="addons/NullGarel.Util/src/NullGarel.Util/NullGarel.Util.csproj" />
</ItemGroup>
```

### Option B - compile the sources straight into your game assembly

Don't add a reference; just exclude the library's build output and csproj-generated files:

```xml
<ItemGroup>
  <Compile Remove="addons/NullGarel.Util/**/obj/**" />
  <Compile Remove="addons/NullGarel.Util/**/bin/**" />
  <PackageReference Include="MessagePack" Version="3.1.3" />
  <PackageReference Include="MessagePackGodot" Version="1.0.2" />
</ItemGroup>
```

## Which option?

Godot only attaches scripts to nodes in the editor when they are `.cs` files inside the project (`res://`).
So nodes you drop directly into scenes (`ComponentHolder`, `DictPackStressTest`) are most reliable with **Option B**.
Subclassing `AbstractComponent<T>` / `Singleton<T>` from your own game code, plus all the static helpers
(`DictPack`, `SaveLoader`, `NcLogger`, `StateMachine<T>`, ...), work fine from a DLL (Option A or plain DLL).

## Notes

- `SaveLoader.SetupGameSavePath(...)` must be called once before any `SaveLoader`/`NcLogger` saving.
- `.uid` files are Godot editor metadata and are intentionally not part of this repo (`*.uid` is git-ignored).
- Fair warning: I have extracted the util from Sandboxnator and asked Claude to turn it into a library that can be reused in another projects, this is not fully AI generated, the prompt was merely "Make this util into a dotnet library that can be imported into another projects, both as a dll and as a github submodule" with the [Common/Util](https://github.com/NullGarel/Sandboxnator/tree/main/Source/Common/Util) as a zipped folder attachment.
