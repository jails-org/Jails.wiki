## Order & Synchronism

### No component is listening to a `.emit`.

There are some reasons if you are calling a `.emit` method and no other component responds to that.

#### 1. Mismatching event name ( *Most obvious* )
Make sure that you are using the same string value in `.on(':myeventname'...)` and `.emit(':myeventname', ...)`. Both should match.

#### 2. Calling `emit()` on `.init()`
- Avoid at any cost to call `emit()` inside `.init()` function. That's because a child component is loaded and initialized before his parent component. If you need to listen from a parent component, use the `.get()` method to get a child component and call a public method of that child. A child component always will be ready when a parent component starts, don't worry if that child is removed from the DOM, if a parent component calls a public method of a missing component no exceptions will be raised.

- The same problem may occur if 2 components live in the same markup. The left most component should initialize before the right most component. So, the order matters.

```html
<div data-component="my-component1 my-component2 my-component3">...</div>
```