# Debug on Visual Studio Code


## Linux

### Brave
> .vscode/launch.json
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