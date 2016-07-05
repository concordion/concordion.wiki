## Revealing implementation details

Many of the Concordion extensions, including Screenshot, Storyboard, Logging Tooltip and Logback, provide the means to show runtime behaviour.

As described in [David Peterson's blog](http://blog.davidpeterson.co.uk/2011/01/concordion-extensions.html), these allow the specification to express the business requirements without reference to a particular implementation, but reveal the implementation details at runtime, so users can be confident in the implementation:

![testing conflict resolved](http://www.davidpeterson.co.uk/image/agile/testing-conflict-resolved.png)

In addition to revealing implementation details to business and testers, these extensions also aid in debugging.

### Current Extensions

The extensions that currently reveal implementation details include:

| Extension       | Shows            | Per command | Per table row | Per Example | Per Spec | Inline | As a link | Supports Parallel |
| ---------       | ---------------- | ----------- | ------------- | ----------- | -------- | ------ | --------- | ------ |
| Screenshot      | Screenshots      | ✔           | ✖             | ✖           | ✖        |  ✔     | ✖         |  ✔     |
| Logging Tooltip | Logs             | ✔           | ✔             | ✖           | ✖        |  ✔     | ✖         |  ✔     |
| Storyboard      | Screenshots, Text| ✖           | ✔             | ✔           | ✔        |  ✔     | ✖         |  ✔     |
| Logback         | Logs             | ✖           | ✖             | ✔           | ✔        |  ✖     | ✔         |  ✔     |

### Issues to be addressed by this proposal

1. The screenshot/storyboard data is not correlated with the logging data. Correlating this data would be more useful for users, allowing greater insight into what is happening at runtime and aiding in debugging.
2. The choice of how the data is displayed to the user is determined at compile time by the choice of extension.
3. Data is duplicated if you wish to display it in multiple ways - eg. Screenshot + Storyboard store their own copies of the screenshot

## Proposal

Create a unified approach to storing and revealing implementation details.

### Properties

* Unobtrusive - so the readability of the specification is not affected
* Extensibile - eg adding videos or links to videos from SauceLabs
* Flexible - allowing the user to determine what is and isn't displayed in their specification

### Features

* Can display details per command, per example, per specification. For complex commands (eg. execute on a table, verify rows, execute on a list), the information can be displayed per table row or list item.
* Choice of how the information is displayed - eg. inline, linked
* Supports multiple logging frameworks (though some could be restricted eg. in support for parallel runner)

### Constraints
* Screenshots are expensive to take and store in terms of time and disk space. Some decisions must be made at, or prior to, runtime about the amount of data to store.
* Jenkins, by default, disallows inline CSS and all JavaScript. While Jenkins security restrictions can be relaxed, it would be useful to have a Jenkins-compatible version (even if it had reduced a feature set).

### Opportunities
Store the data in a way that would allow comparison between test runs - eg. to allow image comparison between  screenshots

## Initial implementation
Andrew Sumner has created a [HTMLLogger](https://github.com/concordion/concordion-logback-extension/tree/HTMLLogger) branch of the logback extension, which demonstrates some of this functionality.