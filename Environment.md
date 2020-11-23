This page describes basic environment setup of TheFramework everything from file structure to configurations.

## File Structure

Basic directory tree of an empty project looks like this:
```
├───.github
│   └───workflows
├───.vscode
├───env
├───dist
└───src
    └───components
        ├───app
        │   ├───controllers
        │   ├───models
        │   ├───services
        │   ├───views
        |   |
        │   └───app.ts
        ├───common
        └───tests
            ├───app
            ├───common
            └───env
```

Let's go through it one by one.
- **.github** - GitHub specific directory, it contains predefined "Build & Test" workflow setup with [**GitHub Actions**](https://docs.github.com/en/free-pro-team@latest/actions/quickstart).
- **.vscode** - This directory contains configuration for **VSCode code editor setup**. Which includes build, debug and test tasks for every environment.
- **env** - Most of the **environment configurations** lie here. It has testing configurations, webpack setup and framework specific linters and loaders.
- **dist** - This directory you will not have on the first installation, but it will come up on you first project build. As you might have guessed the files inside are your build artifacts that you might want to **distribute or deploy**.
- **src** - The heart of the project. All of your **source code** lies here as well as the entry point to the application.
  - **components** - Here are the **components of you project** which are basic building block of the entire system.
    - **common** - All **TheFramework internal logic** lies here. Feel free to modify it if you need that for some reason.
    - **tests** - Here are framework's **unit tests** which could be deleted from your project if you do not need them. Besides, your application tests that you might write later are also meant to be in this directory. Its structure sort of replicates the components folder but also contains tests for the environment. 
    - **app** - This is a place for **your application** to be. You'll likely to spend most of your time in this directory.
      - **controllers/models/services/views** are directories for **types of components** of your application. You can read more about each type in the documentation.
      - **app.ts** - The file of you **application**. You register components here, define their global configurations and handle communications between them.

## Technologies

This is a complete list of technologies that are configured to be used in TheFramework:
- [**NPM**](https://www.npmjs.com/) - Package manager for JS. As well as a great script runner. You should already know how to use this thing, if not go and learn it right now you like really need it!
- [**TypeScript**](https://www.typescriptlang.org/) - JavaScript language preprocessor that brings static typing, great intellisense and compile time error catching. You need to know at least basics of it to be able to write TF applications. *(Learn TypeScript if you haven't yet, it worth you time!)*
- [**Webpack**](https://webpack.js.org/) - An ultimate application blunder. Complies your source code down to a single *(almost)* file, does loaders, optimizations and lots of other cool stuff. You don't really need to know how it works as it already comes preconfigured with the framework, but understanding it would be handy if you are planning to work with loaders or weird file types.
- [**Pug**](https://pugjs.org/) - HTML preprocessor that lets you write cleaner layouts. Also some integrations are implemented to sync pug layouts with TF's data binding. It's extremely intuitive to use, you'll learn it like in a minute.
- [**SASS**](https://sass-lang.com/) - A powerful CSS extension. It really helps to organize your styles with nesting feature and has lots of other cool things. Check it out!
- [**Jest**](https://jestjs.io/) - A testing library that is used in TF. You can write your tests fairly simple and it gets job done. Learn it if you are planning on testing your future application.
- [**ESLint**](https://eslint.org/) - A tool that helps you write cleaner code. Comes preconfigured and with some custom TF-specific rules.
- [**Prettier**](https://prettier.io/) - Forget about manual code beautification forever! This tool does it all for you following the awesome configs provided by TF. 

## VSCode Integration

### Tasks
VSCode tasks are configured to build your project (with Ctrl+Shift+B) and debug your code (with F5) attaching to Chrome or run your Node app in debug mode.

### Extensions
List of VSCode extensions you need to use the full power of all the technologies used in TheFramework.
- [**npm**](https://marketplace.visualstudio.com/items?itemName=eg2.vscode-npm-script) - NPM support. Mainly used to run scripts with *Ctrl+R*, *Shift+R*.
- [**Prettier - Code formatter**](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) - Automatic code formatting.
- [**ESLint**](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) - Use all the ESLint features in your editor.
- [**pug (jade) formatter**](https://marketplace.visualstudio.com/items?itemName=ducfilan.pug-formatter) - Format your pug templates.
- [**Debugger for Chrome**](https://marketplace.visualstudio.com/items?itemName=msjsdiag.debugger-for-chrome) - Attach to browser to debug your code.
- [**Jest**](https://marketplace.visualstudio.com/items?itemName=Orta.vscode-jest) - Jest's testing integration extension.
- [**Coverage Gutters**](https://marketplace.visualstudio.com/items?itemName=ryanluker.vscode-coverage-gutters) - See your test coverage right in the editing window.

## NPM Scripts

These scripts are used to do all kinds of things with your application. There is a brief summary of them in the *README.md* file. You can use the scripts with VSCode by pressing *Ctrl+R*, *Shift+R* or *Ctrl+Shift+P* then typing *npm: Run Script* or by typing in terminal:
```sh
npm run <script>
```

- **start** - Starts your application, which is either a webpack development server or your node app, depending on the environment.
- **release** - Builds a production version of your project into *./dist* folder with all minifications and optimizations in place.
- **build** - Builds your application with webpack including all the debug info like source maps.
- **watch** - Watches all file changes and rebuilds them if necessary.
- **test** - Runs all your tests with Jest.
- **coverage** - Generates a coverage report by testing your code.

Note that start and test scripts could be also used with shortcuts:
```sh
npm start #Start script
npm t #Test script
npm test #Test script
```