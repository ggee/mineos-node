# MineOS development

- `webui.js` starts the Express and Socket.IO web UI. `server.js` handles backend requests, `mineos.js` manages server instances, and `mineos_console.js` provides the CLI.
- The AngularJS client lives in `html/`, with translations in `html/locales/`. Server profile providers live in `profiles.d/` and are loaded by `profiles.js`.
- The main `Dockerfile` uses Node.js 22 and installs dependencies with `npm install`. The project includes native addons, so installation can require a C/C++ build toolchain.
- Run `npm test` in an isolated environment. The Nodeunit suite deletes test data under `/home/runner/minecraft` and assumes host utilities and specific ownership settings. For a quick syntax check, use `node --check path/to/file.js`.
- `npm start` launches the web UI. For a development instance, use `npm start -- --config_file /path/to/config` with a dedicated config based on `mineos.conf`.
