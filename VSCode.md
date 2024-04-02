# VSCode Extension

### Working With Extensions
[Publishing Extension](https://code.visualstudio.com/api/working-with-extensions/publishing-extension)

[vsce](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#vsce)

[vsce](https://github.com/microsoft/vscode-vsce), short for "Visual Studio Code Extensions", is a command-line tool for packaging, publishing and managing VS Code extensions.
[Installation](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#installation)

Make sure you have [Node.js](https://nodejs.org/) installed. Then run:

npm install -g @vscode/vsce

[Usage](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#usage)

You can use vsce to easily [package](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#packaging-extensions) and [publish](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#publishing-extensions) your extensions:

`$ cd myExtension`
`$ vsce package`
`# myExtension.vsix generated`
`$ vsce publish`
`# <publisher id>.myExtension published to VS Code Marketplace`