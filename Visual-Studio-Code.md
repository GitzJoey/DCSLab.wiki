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

# Extension
  [Extension](https://marketplace.visualstudio.com/) are add-ons that allow you to customize and enhance your experience in Visual Studio by adding new features or integrating existing tools. An extension can range in all levels of complexity, but its main purpose is to increase your productivity and cater to your workflow.

  Here is our extension use for development DCSLab :
  * [Auto Close Tag](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-close-tag)
  * [DotENV](https://marketplace.visualstudio.com/items?itemName=mikestead.dotenv)
  * [Laravel Extra Intellisense](https://marketplace.visualstudio.com/items?itemName=amiralizadeh9480.laravel-extra-intellisense)
  * [PHP Intelephense](https://marketplace.visualstudio.com/items?itemName=bmewburn.vscode-intelephense-client)
  * [Laravel Snippets](https://marketplace.visualstudio.com/items?itemName=onecentlin.laravel5-snippets)
  * [PHP Debug](https://marketplace.visualstudio.com/items?itemName=xdebug.php-debug)
  * [PHP Namespace Resolver](https://marketplace.visualstudio.com/items?itemName=MehediDracula.php-namespace-resolver)
  * [Vue Language Features (Volar)](https://marketplace.visualstudio.com/items?itemName=johnsoncodehk.volar)
  * [#region folding for VS Code](https://marketplace.visualstudio.com/items?itemName=maptz.regionfolder)
  * [Highlight Matching Tag](https://marketplace.visualstudio.com/items?itemName=vincaslt.highlight-matching-tag){:target="_blank"}

  Optional :
  * [Thunder Client](https://marketplace.visualstudio.com/items?itemName=rangav.vscode-thunder-client)
  * [~~MySQL~~ (Free version not available)](https://marketplace.visualstudio.com/items?itemName=cweijan.vscode-mysql-client2)
  * [Remote - SSH](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh)
  * [Live Share](https://marketplace.visualstudio.com/items?itemName=MS-vsliveshare.vsliveshare)
  * [Live Share Audio](https://marketplace.visualstudio.com/items?itemName=MS-vsliveshare.vsliveshare-audio)
  * [Live Share Extension Pack](https://marketplace.visualstudio.com/items?itemName=MS-vsliveshare.vsliveshare-pack)
  * [Live Share Whiteboard](https://marketplace.visualstudio.com/items?itemName=lostintangent.vsls-whiteboard)