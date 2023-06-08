Here's some guides for setting up a comfy dev environment. Personally I (Tom) use WebStorm so can offer the most guidance there, but others are welcome to add guides for other editors here.

# WebStorm

## Running commands
Whilst there's an [official Nx plugin](https://plugins.jetbrains.com/plugin/15101-nx-console-idea) for JetBrains IDEs I tend to find it a little buggy, and haven't been able to get debugging working. As such I prefer to use terminal windows for running applications, usually with 2-3 split terminal windows for running the frontend, backend, and other tasks.

One area that the Nx plugin works really well is in the "Run Anything" dialogue, where it gives detailed suggestions for Nx commands, in particular generators. So I find the plugin worth having for that reason.

## Debugging
As above, I just run stuff via CLI, then attach a debugger separately. Debugging Nest and Angular are both very easy:
![WS_Debug_Front](https://github.com/momentum-mod/website/assets/35813309/7889089b-a684-4882-9abd-d24d44fd21a0)
![WS_Debug_Back](https://github.com/momentum-mod/website/assets/35813309/dbd805be-ff26-4aef-abd2-9f7198c49c62)


## Testing
WebStorm has superb native support for Jest, and should detect test suites in any `.spec.ts`/`.e2e-spec.ts` files - just use the buttons in the below image.

![website_–_bitflags spec ts07,06,23,230957](https://github.com/momentum-mod/website/assets/35813309/eff6dd8f-38a7-472c-a647-bb9819b87399)

You can run all the tests in a project using the configurations in the run menu. I've included configurations for the larger projects, and you can add others as needed as below.

![WS_Tests](https://github.com/momentum-mod/website/assets/35813309/4c6d6ccc-3102-448e-820b-cbd64885cbb7)

Note that running the outermost `jest.config.ts` won't work for backend E2E tests. These need to be run with `--runInBand` to avoid DB conflicts. The Jest maintainers have completely ignored the [PR](https://github.com/jestjs/jest/pull/10912) to support this for several years...

## File Scopes
Nx adds a ton of config files for Typescript compilation, tests, linting, etc. that usually you don't need to pay any attention to. WebStorm has a helpful "File Scopes" config that allows you to hide them. I use the below setup with these scopes
```
!file:*.eslintrc.json&amp;&amp;!file:*jest.config.ts&amp;&amp;!file:*project.json&amp;&amp;!file:*/tsconfig.app.json&amp;&amp;!file:*tsconfig*json&amp;&amp;!file:*webpack.config.js&amp;&amp;!file:*cypress.config.ts&amp;&amp;!file:lint-staged.config.js&amp;&amp;!file:.gitignore&amp;&amp;!file:*package.json&amp;&amp;!file:migrations.json&amp;&amp;!file:docker-compose.yml&amp;&amp;!file:package-lock.json&amp;&amp;!file:.prettierrc&amp;&amp;!file:docker-compose.override.yml&amp;&amp;!file:.prettierignore&amp;&amp;!file:commitlint.config.js&amp;&amp;!file:jest.preset.js&amp;&amp;!file:nx.json&amp;&amp;!file:docker-compose.prod.yml&amp;&amp;!file:docker-compose.test.yml&amp;&amp;!file:.eslintignore&amp;&amp;!file[website]:data//*&amp;&amp;!file[website]:.github//*&amp;&amp;!file[website]:.husky//*&amp;&amp;!file[website]:.idea//*&amp;&amp;!file[website]:.vscode//*
```
![WS_Scopes](https://github.com/momentum-mod/website/assets/35813309/857a9541-bbdd-4d09-83a6-b88dae890074)

# VS Code
## Extensions

`.vscode/extensions.json` contains some extension recommendations.

The "Make Hidden" extensions seems like a pretty good alternative to WS's file scopes for if you want to hide the endless configuration files, here's a some exclusion rules:
```json
{
  "files.exclude": {
    ".angular": true,
    ".eslintignore": true,
    ".eslintrc.json": true,
    ".git": true,
    ".github": true,
    ".gitignore": true,
    ".husky": true,
    ".idea": true,
    ".prettierignore": true,
    ".prettierrc": true,
    ".vscode": true,
    "commitlint.config.js": true,
    "data": true,
    "dist": true,
    "docker-compose.override.yml": true,
    "docker-compose.prod.yml": true,
    "docker-compose.test.yml": true,
    "docker-compose.yml": true,
    "jest.config.ts": true,
    "jest.preset.js": true,
    "lint-staged.config.js": true,
    "migrations.json": true,
    "node_modules": true,
    "nx.json": true,
    "package-lock.json": true,
    "package.json": true,
    "tsconfig.base.json": true,
    "**/tsconfig.*": true,
    "**/.eslintrc": true,
    "**/jest.config.ts": true,
    "**/project.json": true,
    "**/package.json": true,
    "**/webpack.config.js": true
  }
}
```

## Testing

[Jest Runner](https://marketplace.visualstudio.com/items?itemName=firsttris.vscode-jest-runner) seems like the best extension for running individual tests, and sets up debugger correctly. I can't emphasize enough how useful it is to be able to debug tests!

![VSC_Tests](https://github.com/momentum-mod/website/assets/35813309/146c05e5-90cc-47bd-949f-032b0e5eb183)
