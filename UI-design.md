All changes to UI (e.g. `Form` and `UserControl`) must be done at 100% scale factor.

If you run Windows at a different scale factor you have the following options:

1. Reset Windows to 100% scale factor, or
2. Run Visual Studio without scaling.

## Run Visual Studio without scaling

Typically Visual Studio will detects that an OS is run at a custom SF and prompts to restart:<br />
![image](https://user-images.githubusercontent.com/4403806/59270744-9c314080-8c95-11e9-81a8-dd51ae677334.png)

If Visual Studio doesn't prompt to do so, you can force it yourself with `/noscale`:<br />
![image](https://user-images.githubusercontent.com/4403806/59431442-4d67e000-8e28-11e9-91e0-029b2dbc8e9f.png)

See also: <https://docs.microsoft.com/en-us/dotnet/framework/winforms/disable-dpi-awareness-visual-studio>
