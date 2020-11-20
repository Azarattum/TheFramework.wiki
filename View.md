**View** component is used to create and style layouts.

Views are stored in:
```sh
src
└───components
    └───app
        └───views
            └───<name> #Name of a view
                ├───<name>.pug
                ├───<name>.scss
                └───<name>.view.ts
```

Typically you have at least 3 files for a single view. One for layout, style and component definition. You can omit the first or the second if you do not need them. Feel free to split your layouts and styles in multiple files, just keep in mind that you might want to abstract some logic to a different view instead.

## Example

Example view included in the source code:

**example.pug**: *empty*

In *.pug* file we write our layout. Checkout [pug documentation](https://pugjs.org/api/getting-started.html) to learn more.

**example.scss**:
```SCSS
view-example {
	///Styles go here
}
```
Each view creates a custom element called `view-<name>`. We want our styles to be view-specific, so it is achieved with [SASS nesting](https://sass-lang.com/guide#topic-3) by using an element selector as a parent.

**example.view.ts**:
```TypeScript
import View from "../../../common/view.abstract";
import Template from "./example.pug";
import "./example.scss";

/**Example view */
export default class Example extends View(Template) {}
```
This file helps us define the view's name and where to look for *.pug* and *.scss* files. Besides, it creates a wrapper around the layout, for it to be used as a component.

## Features

### Data attributes
Attributes defined as `data-<something>` are passed to the initial view render as [pug locales](https://pugjs.org/api/reference.html#pugrendersource-options-callback). So they can be [interpolated as variables](https://pugjs.org/language/interpolation.html) and even used with data-binding in a controller.

**index.pug**:
```pug
view-article(data-title="Hello" data-content="Loading...")
view-article(data-title="World" data-content="Loading...")
```

**article.pug**:
```pug
h2=title
p=content
```

As a result we will have something like this (without all data-binding stuff):
```html
<view-article data-title="Hello" data-content="Loading...">
    <h2>Hello</h2>
    <p>Loading...</p>
</view-article>
<view-article data-title="World" data-content="Loading...">
    <h2>World</h2>
    <p>Loading...</p>
</view-article>
```
The real content could be fetched later by a controller.