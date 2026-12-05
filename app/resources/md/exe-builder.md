It's possible to bundle scripts and assets into a single SFX executable. This comes in handy if you want to ship your scripts or scripted apps to users who don't have an AquaShell installation on their machine. AquaShell EXE Builder is a scripted application for exactly that task. It leverages IExpress and Resource Hacker to bundle your files into an EXE, as well as brand your EXE with version information and a custom icon.

<img src="/img/exe-builder.png" alt="screenshot"/>

## System requirements

The following system requirements must be met to use the builder tool.

- IExpress (is shipped with every Windows version including Windows 11)
- Resource Hacker (can be obtained via various download websites)

**Note: Resource Hacker must be installed via setup as the scripted app can then determine its installation path.**

## Usage instructions

- Select base folder of your script files
- Select main / entrypoint script
- Specify your application name
- Specify your application version
- Specify your application description
- Specify the application author
- Specify legal copyright information
- Select an icon (*.ico) for the application
- Click the **Make build** button to create your EXE

The resulting EXE will be generated inside the choosen target folder. You can then ship the EXE to your users.

**Important: Always use a new version identifier for each new shipped build. This is required due to the internal working mechanism of the SFX extraction process.**