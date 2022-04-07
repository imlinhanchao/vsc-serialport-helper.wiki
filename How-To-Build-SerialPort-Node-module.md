If your vscode version was updated and then the extension `vsc-serialport-helper` does not work properly. You can rebuild the Serial Port Node module to make it work.

1. Install Node. https://nodejs.org/ Install the Last LTS version.
2. Install node-gyp. https://github.com/nodejs/node-gyp#installation For the different OS, you must install some other tool first.
2. Open `/<Your User Folder>/.vscode/extensions/hancel.serialport-helper-0.0.13/node_modules/@serialport/bindings` in Terminal.
3. Execute command `node-gyp rebuild --target=<electron version> --arch=<ia32/x64> --dist-url=https://atom.io/download/electron`. You can check it in VSCode `Help > About`. The `arch` must be the same as your platform.
4. Open `/<Your User Folder>/.vscode/extensions/hancel.serialport-helper-0.0.13/node_modules/usb-detection` in Terminal. Execute the same command.
5. And then restart your vscode. It will work.