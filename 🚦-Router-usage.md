* Associate a Component to an url using the RouterComponent

```js
RouterComponent
  .add('/foo', 'foo', FooComponent)
  .add('/bar/:id', 'bar', BarComponent)
  .run(new AppComponent)
```

* Navigate to a component

```js
RouterComponent.navigate('foo');
```
