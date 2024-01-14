# Debug on Visual Studio Code
1. Create the file `.vscode/launch.json`
2. Hit the **F5** key or in the navigation bar click **Run** > **Start Debugging**.

## Linux

### Brave
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "chrome",
            "request": "launch",
            "name": "Open web page",
            "file": "<Specify file path here>",
            "runtimeExecutable": "/snap/brave/current/opt/brave.com/brave/brave"
        }
    ]
}
```