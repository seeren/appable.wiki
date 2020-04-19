## 🍰 Usage

Component and template principles.

### Component

Component have at least a **selector** and a **template** and a **style** file.

```js
import { Component } from "appable";
import template from "./foo.component.html";
import "./foo.component.scss";

export class FooComponent extends Component {

  constructor() {
    super({ selector: "foo", template: template });
    this.counter = 0;
  }

  increment() {
    return this.counter++;
  }

}
```

### Template

`Template` use ES6 strings with access to attributes and methods

*foo.component.html*
```html
<!-- Interpollate "counter" attribute -->
<h1>${counter}</h1>

<!-- Trigger "increment" method -->
<button onclick="increment()">Click</button>
```
Component is updated if an event handler return a value