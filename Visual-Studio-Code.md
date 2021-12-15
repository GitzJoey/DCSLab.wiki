# Firefox JS Debugger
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
				"url": "http://localhost:8000",
				"path": "${workspaceFolder}/resources"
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
