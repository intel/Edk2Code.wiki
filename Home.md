Welcome to the Edk2Code wiki!

This extension is intended to help EDK2 developers by providing EDK2 file awareness to Visual Studio Code.

Content:

- [Index source code](https://github.com/intel/Edk2Code/wiki/Index-source-code)
- [Functionality](https://github.com/intel/Edk2Code/wiki/Functionality)
- [Settings](https://github.com/intel/Edk2Code/wiki/Settings)
- [Workspace settings](https://github.com/intel/Edk2Code/wiki/Workspace-settings)

# Requirements
#### [Visual Studio Code](https://code.visualstudio.com/download) `^1.77.0`
#### Cscope
Cscope is used for some C related functionality of the extension. On windows systems the cscope comes already included in the extension.

For linux systems you need to install cscope manually.

Ubuntu installation example: `sudo apt install cscope`

Additionally, you can use the vscode setting `edk2code.cscopeOverwritePath` to point cscope to your preferred installation path.
