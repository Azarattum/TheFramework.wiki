Here we cover some of built-in components.

Most of them are optional, so they might be deleted from your project if you are non planning on using them.

## Utils
*This is the only required component, as some internal logic depends on it.*

Utils class is built mostly on model-like principle. However, its `log` method causes side-effects as it writes to the console, so you cannot really call it a model. It implements some of very useful utilities to be used across the entire application:
- `log(text: string, type: LogType = LogType.INFO):` - A beautiful logging function for writing formatted output to the console. It has 5 logging modes:
  - INFO *(default)* - Just a casual informational log to the console
  - OK - Is used to identify a successful operation
  - WARNING - Shows that something might have gone wrong, and you should take a look on it
  - EROOR - Useful for printing all kinds of errors an exceptions
  - DIVIDER - A big '=' string, with optional title text
- `format(string: string, ...args: string[])` - Formates string using placeholders. Example: `hello {0}!` to `hello world!`, where `world` is your argument.
- `generateID()` - An utility to generate universaly unique ids.
- `convertTo(proto: any, data: any)` - Returns data converted to a given prototype. With respect to object prototypes, array types and primitive types. Supports JSON conversions. If `proto` is undefined the data returns unchanged. Used in [bind decorator](https://github.com/Azarattum/TheFramework/wiki/Controller#bind-decorator).
- `sleep(ms: number)` - A promise based delay function which is a wrapper over native setTimeout.