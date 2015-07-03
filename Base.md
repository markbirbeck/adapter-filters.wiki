The base filter functions are intended to be used by any filter library. They should be named in a 'JavaScripty' way, rather than a way that is appropriate to a particular template library. For example, the function to remove leading and trailing spaces is called `trim()` since that's the name of the function in JavaScript, even though it is called `strip()` in Liquid.

## concat

Appends characters to a string.

## condenseSpaces

Replaces multiple whitespace characters with a single space.

## extract

Extracts part of a string using a regular expression. If there is no match then the initial input string is returned.

## strftime

Formats dates using [`strftime`](https://www.npmjs.org/package/strftime) specifiers. The first parameter is the desired format and the date is second, so that `bind()` can be used to easily create other functions.

## titlecase

Returns a title cased string based on [John Gruber's title case](http://daringfireball.net/2008/08/title_case_update).

## trim

Remove leading and trailing whitespace.

## xmlEscape

Escapes text for use in XML.