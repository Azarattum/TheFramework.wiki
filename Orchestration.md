Putting everything together.

All components (except for models) are individual independent parts of your application. To finally create a working app you need to connect them all to each other. This is done in *app.ts* file. Empty application with no components looks like this:

```TypeScript
import Application from "../common/application.abstract";

/**
 * Application class
 */
export default class App extends Application {
	/**
	 * Application constructor
	 */
	public constructor() {
		super([
			///Put your components here
		]);
	}

	/**
	 * Initializes the app
	 */
	public async initialize(): Promise<void> {
		///Put components' configurations here
		///  .initialize([Component, arg1, arg2, arg3...], [Component2, ...])
		await super.initialize();
	}
}
```

## Registering Components

Let's say we have an `Exampler` controller and an `Example` view. To put them in you need to import the classes then write the types in super constructor as an array:

```TypeScript
import Application from "../common/application.abstract";
import Exampler from "./controllers/exampler.controller"; //Importing controller
import Example from "./views/expample/example.view";      //Importing view

export default class App extends Application {
	public constructor() {
		super([
			Exampler,
			Example
		]); //Constructing an app with 2 component types
	}
	...
```
Imports are usually automatically managed by your IDE, so you shouldn't worry about them in most cases.

**Order of components is important**! Components of the same type will initialize in the order you put them in. So if you need one to be initialized before another, you should register them appropriately.

## Defining Configurations

Now let's assume we have some arguments in our controller's intialization:
```TypeScript
import Controller from "../../common/controller.abstract";

export default class Exampler extends Controller<never>() {
	public initialize(api: string = "https://localhost"): void {
		///Some logic...
	}
}
```

Now we want to change them using the application global configuration. To do that, we specify these arguments in the application's initialization function:
```TypeScript
public async initialize(): Promise<void> {
	await super.initialize([Exampler, "https://example.com"]);
}
```
`super.initialize` takes any number of arguments, each of them is an array where the first element is a component type and the rest are initialization arguments. Initializing multiple components you might end up with something like this:
```TypeScript
await super.initialize(
	[Exampler, "https://example.com"],
	[EpicController, 42, "epic"],
	[SomeService, {data: 4}],
	...
);
```

## Application Options

There are two extra options you can provide on application construction: 
- `scope` defines the [exposing](https://github.com/Azarattum/TheFramework/wiki/Service#exposing) scope
- `logging` whether the app should log components' initialization to the console

```TypeScript
public constructor() {
	super([], {
		scope: globalThis, 	//Defaults to globalThis
		logging: true		//Defaults to true
	});
}
```

## Handlers

To define how components interact with each other you should use the [events system](https://github.com/Azarattum/TheFramework/wiki/Service#events).