# Requirements:
1. Go to signal_interface and run `node-gyp configure build`
2. Go to electron_app and run `yarn install`

## Mac
You need the following files:
(to be continued)

Run
1. `yarn clear-build`
2. `yarn package`
3. `yarn release`
The last command will create the necessary files into `electron_app/src/dist/MacInstaller`

## Linux
Run
1. `yarn clear-build`
2. `yarn package`
3. `yarn release`
The last command will create the necessary files into `electron_app/src/dist/LinuxInstaller`