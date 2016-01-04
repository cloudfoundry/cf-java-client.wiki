The operations API is intended to be a programmatic equivalent to the `cf` Command Line Interface (CLI). The following guidelines describe this equivalence.

* The operations API should attempt to mirror the _semantics_ of the CLI. In particular, the same REST API calls should be used to implement each operation in the API and CLI (except that the API should avoid using the deprecated `?inline-relations-depth=<n>` query parameter. 
* The structure of `cf` commands should map to the structure of the operations API.
* Although the detailed syntax of the operations API is different from the CLI's syntax, the mapping between the two should be close and intuitively obvious.
* API responses may contain _more_ information than is output by the CLI. For example, if a suitable GUID is available without making additional requests, it should be included in the response even when the GUID is not output by the CLI.
* API response types should capture the information output by the CLI, even when this is not intrinsic to the types. For instance, the operations API for listing routes returns `Route` instances which include the applications, if any, bound to the route even though an application is not strictly part of a route. This corresponds to the output of `cf routes`.
* When one operation returns more details than another operation for a given response type, distinct return types may be used. For example, the operation returning fewer details could return an object of type `XxxSummary` and the operation returning more details could return an object of type `XxxDetails`. (`XxxDetails` is not a subclass of `XxxSummary` - this doesn't work with Lombok.)
* When a _single_ operation can return varying levels of detail depending on input options, the corresponding response type may include a reference to another class holding the details. A `null` reference is understood to mean the details are omitted. This is preferable to returning a `XxxSummary` type and requiring the user to downcast it to `XxxDetails` when details were requested.

### Tips for implementing
* The text `new Function` should only appear immediately after `return`, and at the beginning of a line. If it's anywhere else you should be able to extract the function out into a method.
* Private methods should be `static`. This ensures that any fields you need have to be explicitly supplied to the method.