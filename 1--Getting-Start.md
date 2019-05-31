MongoDB Admin is a cross platform user interface (GUI) to handle all your MongoDB connections/databases needs. MongoDB Admin is fully responsive and should work on a range of devices.

## Installation

1. Navigate to a folder and : `git clone https://github.com/hatamiarash7/MongoDB_Admin && cd MongoDB_Admin`
2. Install dependencies: `npm install`
3. Start application: `npm start`
4. Visit [http://127.0.0.1:1234](http://127.0.0.1:1234) in your browser

## Electron App

MongoDB Admincan also be used as a cross platform Electron application. Due to the size of Electron it will need to be built manually.

To build for Mac:

`$ npm run-script packageOsx`

To build for Windows:

32-Bit : `$ npm run-script packageWin32`
64-Bit : `$ npm run-script packageWin64`

To build for Linux:

`$ npm run-script packageLinux`

The executable project will be in the `/releases` folder.