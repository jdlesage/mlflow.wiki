# Python
Refer to https://code.visualstudio.com/docs/python/python-tutorial

Create the following configuration in `launch.json`
```yaml
        {
            "name": "Server",
            "type": "python",
            "request": "launch",
            "module": "flask",
            "env": {
                "FLASK_APP": "mlflow.server",
                "FLASK_ENV": "development",
                "FLASK_RUN_HOST": "0.0.0.0",
                "FLASK_DEBUG": "0"
            },
            "args": [
                "run",
                "--no-debugger",
                "--no-reload"
            ],
        }
```

# Javascript (using chrome)

## Connect the debugger
It is nicely explained in the Mlflow JS README.md: https://github.com/mlflow/mlflow/blob/master/mlflow/server/js/README.md
Make sure to use the correct `webRoot`

```yaml
        {
            "name": "Client",
            "type": "chrome",
            "request": "launch",
            "url": "http://XXX.XXX.XXX.XXX:3000",
            "webRoot": "${workspaceRoot}/mlflow/mlflow/server/js",
            "sourceMapPathOverrides": {
                "webpack:///src/*": "${webRoot}/*"
            },
        },
```

## Run the development server
You must create a task to run `npm start`. This one must be configured in `tasks.json` and run with `Ctrl+Shift+B`

```yaml
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "start", 
            "type": "npm",
            "script": "start",
            "path": "mlflow/server/js/",
            "group": {
                "kind": "build",
                "isDefault": true
            }
        }
    ]
}
```
# Putting all together
In `launch.json` you can compose everything :

```yaml
    "compounds": [
        {
            "name": "Server/Client",
            "configurations": [
                "Client",
                "Server"
            ],
            "preLaunchTask": "start"
        }
    ]
```

# Javascript unittests

In order to be integrated in visual code, it needs to use jest to run tests: https://github.com/mlflow/mlflow/pull/2597

Then install jest extension: https://github.com/jest-community/vscode-jest

And add this config in vscode: `"jest.rootPath": "mlflow/server/js"` 

To be able to launch tests in debugger add this config in your launch.json

```yaml
{
            "type": "node",
            "name": "vscode-jest-tests",
            "request": "launch",
            "program": "${workspaceFolder}/mlflow/server/js/node_modules/.bin/jest",
            "args": [
                "--runInBand"
            ],
            "cwd": "${workspaceFolder}/mlflow/server/js",
            "console": "integratedTerminal",
            "internalConsoleOptions": "neverOpen",
            "disableOptimisticBPs": true
        }
```
