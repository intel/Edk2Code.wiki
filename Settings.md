Edk2Code stores your DSC and DEFINES information in your [workspace settings](https://code.visualstudio.com/docs/getstarted/settings). This settings file is located in `${workspaceFolder}\.vscode\settings.json`

![Settings](https://github.com/intel/Edk2Code/assets/62723455/c28f3f62-cddc-4d58-b406-eea1b3b411d2)

## List of settings

### Edk2code: Show Edk2 Language Warnings

Enable/Disable warning messages in output window when some EDK2 language issues are found.
> This feature is WIP.

----

### Edk2code: Main Dsc File

This is the DSC file used to parse your project, you can add multiple DSC files but could create some confusion.
> This setting is automatically configured when source code is [indexed](https://github.com/intel/Edk2Code/wiki/Index-source-code)

----

### Edk2code: Build Defines

This is the list of defines used to parse your DSC files. you should follow the format of the definition `{key}={value}`.
> This setting is automatically configured when source code is [indexed](https://github.com/intel/Edk2Code/wiki/Index-source-code)

----

### Edk2code: Build Package Paths

List of include paths used to parse your DSC file.
> This setting is automatically configured when source code is [indexed](https://github.com/intel/Edk2Code/wiki/Index-source-code)

----

### Edk2code: Log Level

Used to debug the extension development. Its recommended to keep on None unless you are debugging the Edk2Code extension.

----

### Edk2code: Dim Unused Libraries

Will dim libraries in DSC files if they are not compiled or used by any module.

----

### Edk2code: Generate Ignore File

Generates `.ignore` file as part of [source index process](https://github.com/intel/Edk2Code/wiki/Index-source-code)

----