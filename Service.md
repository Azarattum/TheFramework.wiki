**Service** component runs in a separate thread and perfectly suits for heavy computation.

Services are stored in:
```
src
└───components
    └───app
        └───services
```

Since services run in a different thread from the application, all their **public interfaces have to be asynchronous**. Other than that they should feel no different from controllers. All the data passing between threads is managed by [comlink](https://github.com/GoogleChromeLabs/comlink) and service loaders. Keep in mind that complex structures are [structure cloned](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Structured_clone_algorithm) as it usually happens with workers (except for [SharedArrayBuffers](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer)). Or you can transfer data with [comlink's transfer](https://github.com/GoogleChromeLabs/comlink#comlinktransfervalue-transferables-and-comlinkproxyvalue) (see [code below](https://github.com/Azarattum/TheFramework/wiki/Service#transferables)).

## Example

Exampler service included in the source code:
```TypeScript
import Service from "../../common/service.abstract";

/**
 * Example of a service.
 * Best practice to name services as `something(er/or)`
 */
export default class Exampler extends Service<"">() {
	/**
	 * Initialization of Exampler service
	 */
	public async initialize(): Promise<void> {
		///Service initialization logic goes here
	}
}
```

According to the comment above the component, we should name services as `something(er/or)`. It's nothing more than just a convention to not confuse services with views (which might have the same name). Similar logic applies to controllers. In practice, services and controllers are rarely have similar names, unlike controllers-views or services-views. So, it's just a little tip to help differentiate between them.

## Usage

**exampler.service.ts**:
```TypeScript
	...
	public meaning: number = 42;
	...
	public async getMeaning(): Promise<number> {
		return 42;
	}
	...
```
**app.ts**:
```TypeScript
	...
	const exampler = this.getComponent(Exampler);
	await exampler.getMeaning(); //42
	await exampler.meaning; //42
	...
```
Where `this.getComponent(Exampler)` is just a way we get a single instance of `Exampler` in our application. It looks like we are talking directly to the Exampler object, but actually there is a complex logic hidden behind proxies to make the process seamless.

Note that we use **await even with properties**! Because loading data from another thread is asynchronous regardless of its origin.

### Transferables

If you wish to use transferables, you need to wrap them in [comlink's transfer](https://github.com/GoogleChromeLabs/comlink#comlinktransfervalue-transferables-and-comlinkproxyvalue). To do that, you have to install [comlink](https://www.npmjs.com/package/comlink) as a **direct** project dependency:
```sh
npm install comlink
```

Then you will be able to transfer objects, such as [OffscreenCanvas](https://developer.mozilla.org/en-US/docs/Web/API/OffscreenCanvas):

**exampler.service.ts**:
```TypeScript
	...
	private canvas: OffscreenCanvas | null = null;
	...
	public async setCanvas(canvas: OffscreenCanvas): Promise<void> {
		this.canvas = canvas; //Canvas is set!
	}
	...
```
**app.ts**:
```TypeScript
import { transfer } from "comlink";
	...
	const exampler = this.getComponent(Exampler); //Get the service
	const canvas = document.getElementsByTagName("canvas")[0]; //Get the canvas
	const offscreen = canvas.transferControlToOffscreen(); //Create offscreen canvas
	const transferable = transfer(offscreen, [offscreen]); //Make it transferable
	await exampler.setCanvas(transferable); //Call set canvas in service
	...
```