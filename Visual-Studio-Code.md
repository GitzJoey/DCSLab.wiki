# Firefox JS Debugger
  The JavaScript Debugger enables you to step through JavaScript code and examine or modify its state to help track down bugs.

  * Requirement  
    [Debugger for Firefox](https://marketplace.visualstudio.com/items?itemName=firefox-devtools.vscode-firefox-debug)

  * Launch Configurations
    ```
	{
		"name": "Firefox JS Debugger",
		"type": "firefox",
		"request": "launch",
		"reAttach": true,
		"url": "http://localhost:8000/",
		"webRoot": "${workspaceFolder}/public",
		"pathMappings": [
			{
				// Start 
				"url": "webpack:///resources/js/start",
				"path": "${workspaceFolder}/resources/js/start"
			},
			{
				// Midone
				"url": "webpack:///resources/js/midone",
				"path": "${workspaceFolder}/resources/js/midone"
			},
			{
				// node_modules
				"url": "webpack:///node_modules",
				"path": "${workspaceFolder}/node_modules"
			}
		],
		"log": {
			"consoleLevel": {
				"PathConversion": "Error", //"Debug",
				"default": "Error"
			}
		}
	},
    ```
