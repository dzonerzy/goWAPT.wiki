# Scanner
The Scanner class is the class used to register plugins and notify goWAPT about passed tests.

## Methods
Below the list of available methods:
* [registerPlugin](#registerplugin)
* [makePassedTest](#makepassedtest)

### registerPlugin
`registerPlugin` is the method used to register a new plugin inside goWAPT Scan engine, below and example:

```js
// Signature
// Scanner.registerPlugin(string plugin_name, string plugin_description, int risk)

Scanner.registerPlugin("Plugin Name", "Plugin Description", ScanType.RISK_INVASIVE)
```
This method will return a string containing the registered plugin name (it must be used with makePassedTest)

### makePassedTest
`makePassedTest` is the method used to create a new passed test, it must be used when vulnerability is found, below an example:

```js
// Signature
// Scanner.makePassedTest(string description, string request, string response, string pattern, Parameter param, int confidence, int severity, string plugin_name)

apache = Scanner.registerPlugin("Apache-Disc", "Try to check for non standard Apache Server Header", ScanType.RISK_NOT_INVASIVE)
vuln = Scanner.makePassedTest("Apache diclose information via Server Header", base_request, response, server,{"name": "Server"}, Vuln.CONFIDENCE_FIRM, Severity.INFO,apache)
```
it will return a test object that must be inserted inside an array of vulnerabilities when the test method ends.

```js
apache = Scanner.registerPlugin("Apache-Disc", "Try to check for non standard Apache Server Header", ScanType.RISK_NOT_INVASIVE)

function test(base_request){
   vulnerabilities = []
   vuln = Scanner.makePassedTest("Apache diclose information via Server Header", Utils.httpToString(base_request), "EMPTY RESPONSE", server,{"name": "Server"}, Vuln.CONFIDENCE_FIRM, Severity.INFO,apache)
   vulnerabilities.push(vuln)
   return vulnerabilities
}
```

### Additional Topics
* [ScanType](ScanType)
* [Utils](Utils)
* [Vuln](Vuln)
* [Severity](Severity)