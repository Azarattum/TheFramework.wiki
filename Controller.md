**Controller** components determine the behavior of your application.

Controller are stored in:
```
src
└───components
    └───app
        └───controllers
```

Usually controllers will be the most frequently used building block in your application. You use them to define logic for user interactions and update UI accordingly. There are two types of controllers: [non-relational](https://github.com/Azarattum/TheFramework/wiki/Controller#non-relational) and [relational](https://github.com/Azarattum/TheFramework/wiki/Controller#relational).

## Example

Exampler controller included in the source code:

```TypeScript
import Controller, { Relation } from "../../common/controller.abstract";

/**
 * Example of a controller.
 * It has `Relation.Default` which means association with DOM, but
 * no data binding. And the controller cannot emit any events, because
 * type template says `never`, it can be changed to any union string type
 * like `"event1" | "event2" | "event3"`.
 *
 * Best practice to name controllers as `something(er/or)`
 */
export default class Exampler extends Controller<never>(Relation.Default) {
	/**
	 * Initialization of Exampler controller
	 */
	public async initialize(): Promise<void> {
		///Controller initialization logic goes here
	}
}
```

This is a simple [relational controller](https://github.com/Azarattum/TheFramework/wiki/Controller#relational) without [data-binding](https://github.com/Azarattum/TheFramework/wiki/Controller#data-binding) and any [events to emit](https://github.com/Azarattum/TheFramework/wiki/Service#events).

## Non-Relational

Controllers of this type can have only a single instance at a time. Usually they are created at the first page load and persist till the end. They have a [relation](https://github.com/Azarattum/TheFramework/wiki/Components#relation) of `null`. This is the only and default type for node apps. In order to make a browser controller non-relational you have to explicitly specify `Relation.None` in class definition:
```TypeScript
import Controller, { Relation } from "../../common/controller.abstract";

export default class Exampler extends Controller<never>(Relation.None) {
    ...
}
``` 

Non-relational controllers have the [same features as services](https://github.com/Azarattum/TheFramework/wiki/Service#features). Which are [**events**](https://github.com/Azarattum/TheFramework/wiki/Service#events) and [**exposing**](https://github.com/Azarattum/TheFramework/wiki/Service#exposing).

This is the type of controllers you want to use for something similar to services but with some DOM interactions or window access. Checkout some prebuild non-relational components for browser: [Hasher](https://github.com/Azarattum/TheFramework/wiki/Hasher), [Offliner](https://github.com/Azarattum/TheFramework/wiki/Offliner).

## Relational

This is the type of controllers you usually create in browser. They are related to all the elements which have a controller attribute:
```html
<div controller="exampler">
    <p controller="exampler texter"></p>
</div>
```

As you see in the example above, `exampler` and `texter` are some controllers. You can define multiple elements with the same controller. Each of them will have an **independent state** (even if the controller inside itself). Besides, you may add multiple controllers to an element as shown with the paragraph element.

## Features

### Events
Usage is same as with [service's events](https://github.com/Azarattum/TheFramework/wiki/Service#events). Can be used in both [relational](https://github.com/Azarattum/TheFramework/wiki/Controller#relational) and [non-relational](https://github.com/Azarattum/TheFramework/wiki/Controller#non-relational) controllers.

### Exposing
Usage is same as with [service's exposing](https://github.com/Azarattum/TheFramework/wiki/Service#exposing). Can be used in both [relational](https://github.com/Azarattum/TheFramework/wiki/Controller#relational) and [non-relational](https://github.com/Azarattum/TheFramework/wiki/Controller#non-relational) controllers.

### Container
*This feature is only for [relational](https://github.com/Azarattum/TheFramework/wiki/Controller#relational) controllers.*

`this.container` can be used to refer to the related HTML element from a controller. For example:
```pug
div(controller="exampler" data-something="42")
```
```TypeScript
import Controller from "../../common/controller.abstract";

export default class Exampler extends Controller<never>() {
	public initialize(): void {
		//this.container - referes to the `div` element
		this.container //<div controller="exampler" data-something="42"></div>
		this.container.dataset.something //42
	}
}
```

### Element(s) Decorator
*This feature is only for [relational](https://github.com/Azarattum/TheFramework/wiki/Controller#relational) controllers.*

Lets you write `@element` or `@elements` property decorators. Which use query selector within the controller's container to find one or all the matching elements respectively.

The default behavior is to use class selector with the property name, but you can specify a custom selector with `@element(<selector>)`.
If no matching elements were found, `@elements` will return an empty array while `@element` will throw an exception.

Example:
```pug
div(controller="exampler")
    span(class="text")
    div(class="epic")
    div
```
```TypeScript
import Controller, {
	element,
	elements
} from "../../common/controller.abstract";

export default class Exampler extends Controller<never>() {
	@element("span")
	private span!: HTMLSpanElement;
	@element
	private text!: HTMLSpanElement;
	@element
	private nothing!: HTMLSpanElement;
	@elements("div")
	private divs!: HTMLDivElement[];

	public initialize(): void {
		this.span //<span class="text"></span>
		this.text; //<span class="text"></span>
		this.divs; //[div.epic, div]
		this.nothing; //Error: Element ".nothing" does not exist!
	}
}
```