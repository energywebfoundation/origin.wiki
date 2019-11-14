# Tips for Developers

## ESLint config for Visual Studio Code

If you want to fix ESlint errors in Visual Studio Code change User/Workspace settings, by editing settings.json file. Add:

```
"eslint.validate": [
    {  
        "language":"javascript",
        "autoFix":true
    },
    {  
        "language":"javascriptreact",
        "autoFix":true
    },
    {  
        "language":"typescript",
        "autoFix":true
    },
    {  
        "language":"typescriptreact",
        "autoFix":true
    }
]
```

### Setup auto-fix linting problems shortcut

1. Go to keyboard bindings settings in VS Code.
2. Search for "ESLint: Fix all auto-fixable problems"
3. Click on found row, `Keybinding` column and set a desired keyboard shortcut (for example CTRL+SHIFT+I)
4. Press enter

## Running on Windows Subsystem for Linux 2

### Debian

#### Configure .env URLs

You need to get WSL instance IP address. Run this command:

```
bash.exe -c "ip addr | grep -Ee 'inet.*eth0'"
```

Grab first IP address and then, for example, before running:

```
TAG=canary ./origin-docker-run.sh
```

Change `BACKEND_URL` in .env file to be using that IP address you just got. For example if command output was:

```
inet 171.11.151.33/20 brd xxx.xx.xxx.xxx scope global eth0
```

Then `BACKEND_URL` should be:

```
171.11.151.33:3030
```

