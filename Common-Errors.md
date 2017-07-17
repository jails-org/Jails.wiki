## Order & Synchronism

### No component is listening to a `.emit`.

There are some reasons if you are calling a `.emit` method and no other component responds to that.

#### 1. Mismatching event name ( *Most obvious* )
Make sure that you are using the same string value in `.on('myeventname'...)` and `.emit('myeventname', ...)`. Both should match.

#### 2. Components are not related ( *Less obvious* )
You can only listen to a child component or if the components lives in the same markup. If the components that you're trying to relate are siblings then use instead `.subscribe()` and `.publish()`.

#### 3. Calling `emit()` on `.init()`
- Avoid at any cost to call `emit()` inside `.init()` function. That's because a child component is loaded and initialized before his parent component. If you need to listen from a parent component, use the `.get()` method to get a child component and call a public method of that child or just execute everything you need on child `.init()` function, if none of the last works for you, you can also make the relationship using `.publish()`\`.subscribe()`.

A child component always will be ready when a parent component starts, don't worry if that child is removed from the DOM, if a parent component calls a public method of a missing component no exceptions will be raised.

- The same problem may occur if 2 components live in the same markup. The left most component should initialize before the right most component. So, the order matters.

```html
<div data-component="my-component1 my-component2 my-component3">...</div>
```

### Component does not execute a method.

#### 1. Mismatching method name ( *Most obvious* )
Make sure that you are calling the right method name.

#### 2. Components are not related ( *Less obvious* )
Components must be in the same markup, or they must be parent/child. In the case of parent and child relationship, just the parent component can call `.get()` to get the child component reference.

#### 3. Calling a public method on `init()`
This can be a problem only if the components live in the same markup. In the case: `data-component=A B` if component `A` tries to call a method on `B` immediately or using `init()` the method would not be called. Because components are initialized from left to right.

To fix that use `.subscribe()` or `.publish()` instead of change order of components on markup.


