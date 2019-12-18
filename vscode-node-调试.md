http://www.ruanyifeng.com/blog/2018/03/node-debugger.html

launch.json
```
{
  // Use IntelliSense to learn about possible attributes.
  // Hover to view descriptions of existing attributes.
  // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "node cli",
      "skipFiles": [
        "<node_internals>/**"
      ],
      "program": "${workspaceFolder}/src/index.js"
    }
  ]
}
```

```
{
  // Use IntelliSense to learn about possible attributes.
  // Hover to view descriptions of existing attributes.
  // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "node cli",
      "skipFiles": [
        "<node_internals>/**"
      ],
      "program": "${file}" // 鼠标放在那调试的文件
    }
  ]
}
```
```
    {
      "type": "node",
      "request": "launch",
      "name": "node cli NPM",
      "runtimeExecutable": "npm",
      "runtimeArgs": ["run", "dev"],
      "port": 9229
    },
"dev": "node --inspect-brk ./src/index.js",
```

```
   {
      "type": "node",
      "request": "attach",
      "name": "node cli attach",
      "processId": "${command:PickProcess}"
    }

  "dev": "node --inspect-brk ./src/index.js",

debug console 配合
```

