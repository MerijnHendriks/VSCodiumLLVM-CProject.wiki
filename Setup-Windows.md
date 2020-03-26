## Notes
- Clang requires MSVC BuildTools
- CodeLLDB requires python

## Requirements
- Windows 7 SP1 x64 or newer
- 6 GB of free space on the windows partition
- internet connection (for installation only)

## Setting up the environment

### 1. Visual Studio 2019 Build Tools
1. Download "Build Tools for Visual Studio 2019" setup [here](https://visualstudio.microsoft.com/downloads/)
2. Select the following workloads:
  - C++ Build Tools
3. Select the following components:
 - MSVC v142 - VS 2019 C++ x64/x86 build tools (v14.25)
 - Windows 10 SDK (10.0.16299.0)

### 2. Install llvm
1. Download llvm windows setup [here](http://releases.llvm.org/download.html)
2. Run the setup (add to PATH)

### 3. Install ninja
1. Download ninja [here](https://github.com/ninja-build/ninja/releases)
2. Create folder C:\Program Files\Ninja\bin
3. Cut-paste ninja.exe into C:\Program Files\Ninja\bin
4. Add C:\Program Files\Ninja\bin to windows environment variables

### 4. Install CMake
1. Download cmake windows setup [here](https://cmake.org/download/)
2. Run the setup (add to PATH)

### 5. Install Python 3.6
1. Download python setup [here](https://www.python.org/downloads/release/python-368/)
2. Run the setup (add to PATH)

### 6. Install VSCodium
1. Download vscodium setup [here](https://github.com/VSCodium/vscodium/releases)
2. Run the setup (add to PATH)

### 7. Install VSCodium extentions
Install the following extentions:
- CodeLLDB: [here](https://marketplace.visualstudio.com/items?itemName=vadimcn.vscode-lldb)