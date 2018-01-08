# Scanner
The Scanner class is the class used to register plugins and notify goWAPT about passed tests.

## Methods
Below the list of available methods:
* [registerPlugin](#registerPlugin)
* [makePassedTest](#makePassedTest)

### registerPlugin
`registerPlugin` is the method used to register a new plugin inside goWAPT Scan engine, below and example:

```js
// Signature
// Scanner.registerPlugin(string plugin_name, string plugin_description, int risk)

Scanner.registerPlugin("Plugin Name", "Plugin Description", ScanType.RISK_INVASIVE)
```

### makePassedTest
sssdd