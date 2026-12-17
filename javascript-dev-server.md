### how to run a local dev server with javascript
## 1. install node.js and npm

### Debian / Ubuntu

```bash
sudo apt install nodejs npm
```

### Windows

Install Node.js using Windows Package Manager:

```powershell
winget install OpenJS.NodeJS.LTS
```

Alternatively, download the installer from https://nodejs.org.

npm is included with the Windows Node.js installer.


### verify the installation

```bash
node --version
npm --version
```

### Windows PowerShell troubleshooting

If PowerShell blocks npm because script execution is disabled, run:

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

Alternatively, without changing the execution policy:

```powershell
npm.cmd --version
npx.cmd --version
```

This step is not required on Linux or macOS.

## 2. Start a local development server
navigate to the directory containing your index.html and run
```bash
npx live-server
```
accept the installation prompt if asked then open http://localhost:8080

this runs live-server and it refreshes automatically!

## Stop the development server
Press Ctrl-C in the terminal running live-server.

## Change the port
```bash
npx live-server --port=3000
```
Open http://localhost:3000

## Mental model 
- Node.js: Runs JavaScript outside the browser.
- npm: Installs and manages JavaScript packages.
- npx: Executes JavaScript package commands.
- live-server: Serves static files and automatically
  reloads the browser when files change.

Client-side JavaScript is executed by the browser,
not by Node.js.

## Localhost only

To restrict the server to the local machine:

```bash
npx live-server --host=127.0.0.1
```
