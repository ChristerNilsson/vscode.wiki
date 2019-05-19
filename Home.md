[[Automatic reload of browser when a file is saved in VS Code|Automatic-reload-of-browser-when-a-file-is-saved-in-VS-Code]]

### Automatic execution of node when a file is saved in VS Code

* Click on Extensions
* Type in 'Run on Save' in the search field
* Settings:
`
    "emeraldwalk.runonsave": {
        "autoClearConsole": true,
        "commands": [
            {
                "match": "\\.js$",
                "cmd": "cd ${workspaceRoot} && node ${file}",
            },            
        ]
    },
`
* View Output
* Select 'Run on Save'
* Sometimes you need to force a save by entering an insignificant character
