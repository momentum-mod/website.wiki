Here's some guides for setting up a comfy dev environment. Personally I (Tom) use WebStorm so can offer the most guidance there, but others are welcome to add guides for other editors here.

# WebStorm

## Running commands
Whilst there's an [official Nx plugin](https://plugins.jetbrains.com/plugin/15101-nx-console-idea) for JetBrains IDEs I tend to find it a little buggy, and haven't been able to get debugging working. As such I prefer to use terminal windows for running applications, usually with 2-3 split terminal windows for running the frontend, backend, and other tasks.

One area that the Nx plugin works really well is in the "Run Anything" dialogue, where it gives detailed suggestions for Nx commands, in particular generators. So I find the plugin worth having for that reason.

## Debugging
As above, I just run stuff via CLI, then attach a debugger separately. Debugging Nest and Angular are both very easy. Go to Run > Edit Configurations and add one configuration for each.

### Frontend
Add a JavaScript Debug configuration with:

- **URL:** `http://localhost:4200`
- **Browser:** Chrome

Start the frontend with `npx nx run frontend:serve`, then debug this configuration. It opens a browser window with the debugger attached.

### Backend
Add an Attach to Node.js/Chrome configuration with:

- **Host:** `localhost`
- **Port:** `9229`
- **Attach to:** Chrome or Node.js > 6.3 started with --inspect
- **Reconnect automatically:** optional, but saves you reattaching whenever the backend restarts

Start the backend with `npx nx run backend:serve`, which opens the debug port by default, then debug this configuration.

## Testing
All tests use Node's built-in test runner, in files ending `.test.ts`. WebStorm supports it natively, but you need to set up a configuration template first.

### Running and debugging individual tests
Go to Run > Edit Configurations > Edit configuration templates > Node.js Test Runner, and set:

- **Language:** TypeScript
- **Loader:** ts-node
- **Node options:** `--test -r ./tools/node-test-bootstrap.cjs`
- **Working directory:** the repo root

You can then use the run/debug buttons in the gutter of any test file. The bootstrap script works out which project the file is in and sets up the right environment.

Existing configurations don't pick up template changes. If a test is still using old settings, delete its configuration and run it from the gutter again.

E2E tests need Valkey and RustFS running: `docker compose up -d --wait valkey rustfs`.

### Running every E2E test
To run or debug the whole E2E suite in WebStorm, add a Node.js Test Runner configuration with:

- **Language:** TypeScript
- **Loader:** ts-node
- **Node options:** `--test-concurrency=1 -r ts-node/register -r tsconfig-paths/register -r reflect-metadata -r ./src/support/e2e-setup.ts`
- **Working directory:** `<repo root>/apps/backend-e2e`
- **Environment variables:** `TS_NODE_PROJECT=tsconfig.spec.json;TS_NODE_TRANSPILE_ONLY=true`
- **Test directory:** `<repo root>/apps/backend-e2e/src/webstorm`

That directory contains a single file that loads all the others, so they share one process and one app. Don't point it at `src`, which starts a new app for every file.

If you don't need the debugger, `npx nx run backend-e2e:e2e` is faster, as it splits the tests between several workers. For other projects, use `npx nx run <project>:test`.

#### "This Environment was initialized without a V8::Inspector"
Some nonsense whenever you debug a test, can ignore it. It comes from the test runner's parent process, which doesn't run any tests. The debugger still attaches to the process that does. See [nodejs/node#48467](https://github.com/nodejs/node/issues/48467).

## File Scopes
Nx adds a ton of config files for Typescript compilation, tests, linting, etc. that usually you don't need to pay any attention to. WebStorm has a helpful "Scopes" setting that allows you to hide them.

Go to Settings > Appearance & Behavior > Scopes, add a local scope called "Source Files", and paste this in as the pattern:
```
!file:*eslint.config.mjs&&!file:*project.json&&!file:*package.json&&!file:*tsconfig*json&&!file:*webpack.config.js&&!file:*.nxignore&&!file:package-lock.json&&!file:nx.json&&!file:commitlint.config.js&&!file:lint-staged.config.js&&!file:docker-compose*.yml&&!file:.editorconfig&&!file:.gitignore&&!file:.gitmodules&&!file:.prettierignore&&!file:.prettierrc&&!file:apps/frontend/.postcssrc.json&&!file:apps/frontend/proxy.conf.json&&!file:.angular//*&&!file:.claude//*&&!file:.github//*&&!file:.husky//*&&!file:.idea//*&&!file:.nx//*&&!file:.vscode//*&&!file:data//*
```
Then choose "Source Files" from the dropdown at the top of the Project tool window. Switch back to "Project" when you need to see everything.

# VS Code
## Extensions
`.vscode/extensions.json` contains some extension recommendations.

## Testing
Open a test file, select "Debug current test file" in the Run and Debug panel, and press F5. This works for every project's tests. I can't emphasize enough how useful it is to be able to debug tests!

To run a single test, add `"--test-name-pattern=<test name>"` to that configuration's `runtimeArgs` in `.vscode/launch.json`. Don't commit that change.

E2E tests need Valkey and RustFS running: `docker compose up -d --wait valkey rustfs`.