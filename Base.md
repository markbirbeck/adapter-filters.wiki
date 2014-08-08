The base filter functions are intended to be used by any filter library. They should be named in a 'JavaScripty' way, rather than a way that is appropriate to a particular template library. For example, the function to remove leading and trailing spaces is called `trim()` since that's the name of the function in JavaScript, even though it is called `strip()` in Liquid.

## condenseSpaces

Replaces multiple whitespace characters with a single space.

## date

Formats dates using `[strftime](https://www.npmjs.org/package/strftime)` specifiers.

## trim

Remove leading and trailing whitespace.
