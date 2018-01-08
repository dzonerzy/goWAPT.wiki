# Utils
Utils as the name implies it's the main utility class and provide the user an easy way to interact with the request and the responses from and to the target.

## Methods
Below the list of methods:
* [httpToString](#httptostring)
* [setParameter](#setparameter)
* [getParameter](#getparameter)
* [getAllParameters](#getallparameters)
* [deleteParameter](#deleteparameter)
* [addParameter](#addparameter)

### httpToString
`httpToString` is the method used to convert an `http.Request` or `http.Response` object to its string representation, below an example:

```js
// Signature
// Utils.httpToString(object request_response)

function test(base_request) {
  var request_string = Utils.httpToString(base_request)
}
```

### setParameter
`setParameter` is the method used to modify a parameter inside an `http.Request` or `http.Response` object, below an example:

```js
// Signature
// Utils.setParameter(parameter param, string value)

function test(base_request) {
  // retrieve pluto parameter
  var p = Utils.getParameter(base_request, "pluto")
  // change value of pluto parameter
  Utils.setParameter(pluto, "new-value")
}
```

### getParameter
`getParameter` is the method used to retrieve a parameter from an `http.Request` object, below an example:

```js
// Signature
// Utils.getParameter(http.Request req, string parameter_name)

function test(base_request) {
  // retrieve pluto parameter
  var p = Utils.getParameter(base_request, "pluto")
  // get parameter value
  var value = p.curValue;
}
```

### getAllParameter
`getAllParameter` is the method used to retrieve every parameter from an `http.Request` object, below an example:

```js
// Signature
// Utils.getAllParameter(http.Request req)

function test(base_request) {
  // Get all parameters
  var all_parameters = Utils.getAllParameters(base_request);
  // Loop each parameter
  for(var i=0; i<all_parameters.length; i++) {
      // get parameter value
      var value = all_parameters[i].curValue;
  }
}
```