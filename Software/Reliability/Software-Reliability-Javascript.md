## Background

https://aweary.dev/fault-tolerance-react/

## React

### Error boundaries

Errors in a React component by default bubble up until the entire app crashes but React v16 introduced [error boundaries](https://reactjs.org/docs/error-boundaries.html) to allow more graceful handling.

* https://github.com/jchiatt/react-chaos
* https://github.com/bvaughn/react-error-boundary

## Testing approaches

### Unit

### Property-based

Write assertions about logical properties a function should fulfill. The library will attempt to generate a test case that falsifies the assertions and then attempts to simplify the case. Can be useful to find unexpected edge cases, especially in functional or algorithmic code.

* https://github.com/jsverify/jsverify
* https://github.com/dubzzz/fast-check
* https://github.com/leebyron/testcheck-js

### Browser based
  * https://www.cypress.io/