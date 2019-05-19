### Automatic reload of browser when a file is saved in VS Code

* Click on Extensions
* Type in 'Live Server' in the search field
* Click on Live Server
* Click on Go Live
* Sometimes you need to force a save by entering an insignificant character

### Automatic execution of node when a file is saved in VS Code

* Click on Extensions
* Type in 'Run on Save' in the search field
* Settings:
`    "emeraldwalk.runonsave": {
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
