<img  src="https://user-images.githubusercontent.com/17710028/78450375-70e16d00-767e-11ea-9bda-8a297aac2395.gif"  align="right" width="35%">  

### Associate a Component to an url

```js
RouterComponent
  .add('/foo', 'foo', FooComponent)
  .add('/bar/:id', 'bar', BarComponent)
  .run(new AppComponent)
```

### Navigate to a component

```js
RouterComponent.navigate('foo');
```

```js
RouterComponent.navigate('bar', { id: 7 });
```

### Retrieve curent route parameter

```js
const id = RouterComponent.get('id');
```
### Retrieve curent route

```js
const route = RouterComponent.get();
```

### Run a component

You can run the component you want but his selector have to be found in the index.html

```html
<html>
<head></head>
<body>
  <!-- Entry point component -->
  <app></app>
    <script src="./dist/index.js"></script>
</body>
</html>
```

Components will be rendered by the RouterComponent, his tag must exists in the entry point template

```html
Hello app
<!-- Router component -->
<router></router>
```

___

By default the first component will be rendered but rewrited URL is allowed and matching component will be routed