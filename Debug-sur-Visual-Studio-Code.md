# Debug sur Visual Studio Code
1. Créez le fichier `.vscode/launch.json`.
2. Appuyez sur la touche **F5** ou dans la barre de navigation cliquez sur *Exécuter*/**Run** > *Démarrer le débogage*/**Start Debugging**.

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