**Model** component defines user-independent behavior.

Models are stored in:
```
src
└───components
    └───app
        └───models
```

## Dos and Don't
Models are **not** allowed to:
- Depend on UI
- Depend on non-model components
- Have side effects

Models are allowed to:
- Be used in other components
- Depend on other models

## Example

Example model included in the source code looks like this:
```TypeScript
/**
 * Represents some example model
 */
export default class Example {
	public constructor() {
		///Model class construction goes here
	}
}
```
As you see, it is just a boilerplate code for a simple JavaScript class without any complex logic or dependencies.

#### A side not about TheFramework's comment style:
Comments starting from `///` are used as placeholders. As a rule you should not have any `///` comments in you production code because you 
typically use them for `///TODO:` or `///FIX:`.

## Use Cases

A typical use case is to model some kind of structure. Anything from a user to a neural network.

A simple example of modeling a user:
```TypeScript
import Utils from "../../common/utils.class";

/**
 * Represents a user
 */
export default class User {
	/**User's display name */
	public name: string;
	/**User's internal id */
	public id: string;

	public constructor(firstName: string, lastName: string) {
		this.name = `${firstName} ${lastName}`;
		this.id = Utils.generateID();
	}
}
```
Here we make use of TF's `generateID` function which is part of `Utils` class.

We can freely add to our user model any methods to further process its data.
```TypeScript
export default class User {
	...
	public hasLastName(lastName: string): boolean {
		//Let's assume that `name` and `last name` 
		// have been already validated and do not contain any spaces.
		return this.name.split(" ")[1] === lastName;
	}
	...
}
```

But we should **not** write any logic that is not suitable for models. For example, rendering which cause side-effects and has a UI dependency:
```TypeScript
export default class User {
	...
	/**
	 * THIS IS WRONG!
	 */
	public render(): void {
		const element = document.getElementById(`user-${this.id}`);
		if (!element) return;
		element.textContent = this.name;
	}
	...
}
```

We want to use a **controller** for that purpose instead:
```TypeScript
import Controller from "../../common/controller.abstract";
import User from "../models/user.class";

export default class Renderer extends Controller<never>() {
	private users: User[] = [];

	public initialize(users: User[]): void {
		//Let's assume that users have been passed from the config
		this.users = users;
	}

	/**
	 * THIS IS RIGHT
	 */
	public renderUsers(): void {
		//Render all the users that we want
		this.users.forEach(user => {
			//Note that we reduced rendering to the controller's scope
			const element = this.container.querySelector(`#user-${user.id}`);
			if (!element) return;
			element.textContent = user.name;
		});
	}
}
```
More on controllers later.