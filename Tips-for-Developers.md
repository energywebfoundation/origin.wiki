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
