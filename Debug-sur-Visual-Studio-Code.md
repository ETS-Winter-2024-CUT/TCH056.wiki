# Informations générale
1. Créez le fichier `.vscode/launch.json`.
2. Appuyez sur la touche **F5** ou dans la barre de navigation cliquez sur *Exécuter*/**Run** > *Démarrer le débogage*/**Start Debugging**.

Par défaut Visual Studio Code essayera d'utiliser Chrome, donc si vous utilisez un autre navigateur web il faudra le spécifier avec le mot clé "`runtimeExecutable`".

## Linux

### Brave
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "chrome",
            "request": "launch",
            "name": "Open current web page",
            "file": "${file}",
            "runtimeExecutable": "/snap/brave/current/opt/brave.com/brave/brave"
        }
    ]
}
```

## MacOS

## Windows

### Brave
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "chrome",
            "request": "launch",
            "name": "Open current web page",
            "file": "${file}",
            "runtimeExecutable": "C:/Program Files/BraveSoftware/Brave-Browser/Application/brave.exe"
        }
    ]
}
```