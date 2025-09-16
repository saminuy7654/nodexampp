Build an Electron desktop application with React as the frontend. The application should function like a “Node.js project manager” (similar to XAMPP but for Node.js).

Requirements:

Bundled Node.js:

Ship the app with Node.js included so the user does not need to install Node globally.

The internal Node binary should be used for running scripts (npm start, node index.js, npm run build).

If needed, bundle npm and yarn as well, so the user can choose their preferred package manager.

Project Management (nodeapps folder):

On first launch, automatically create a folder called nodeapps in the user’s home directory:

Windows → C:\nodeapps

macOS → ~/nodeapps

Linux → /home/{user}/nodeapps

The GUI should show a list of all subfolders inside nodeapps.

Each subfolder represents a Node project.

Actions for Each Project:

Open CMD/Terminal in project folder.

Run app → executes npm start or node index.js.

Build app → executes npm run build.

Start app (production) → executes node dist/index.js or equivalent.

All commands must use the bundled Node runtime.

Global Actions:

Open CMD/Terminal in nodeapps folder (so users can run npm create react-app myApp, etc.).

Refresh project list to detect newly added or deleted projects.

Electron + React Setup:

Use Electron main process + preload script for fs and child_process access.

Use IPC (ipcMain, ipcRenderer) for communication between backend and React frontend.

React should handle rendering the UI (sidebar = project list, main panel = actions).

Cross-Platform Terminal Support:

Windows → open cmd.exe with child_process.spawn("cmd.exe", ["/K"], { cwd: dir }).

Mac/Linux → open system terminal (gnome-terminal, x-terminal-emulator, or bash) with correct cwd.

UI Features:

Minimal dashboard layout.

Sidebar showing all project folders.

Main panel with project-specific action buttons.

Option to toggle Dark/Light mode.

Extra:

Detect if a project has a package.json, and show its scripts inside the app as extra buttons (e.g., if "dev": "next dev" exists, show a Run Dev button).

Automatically handle errors (if npm run build fails, show error log in UI).

All file system and process execution must be sandboxed through Electron preload.
