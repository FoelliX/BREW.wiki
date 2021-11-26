# BREW: Changelog
## 2.0.0
- The rules introduced in 1.2.0 have been moved to the AQL-System ([Rules Tutorial](https://github.com/FoelliX/AQL-System/wiki/Rules)). Nothing has changed, however, more rule options are available now.
- [TaintBench](https://taintbench.github.io) is now supported.
- Bugfixes and tweaks
- ...

## 1.2.0
With BREW version 1.2.0 mainly two improvements are introduced.
Both help to select the best tool associated with any benchmark case.
Futhermore, the new version relies on the up-to-date [AQL-System](https://github.com/FoelliX/AQL-System) (v. 1.2.0).  
*IMPORTANT*: This makes it mandatory to upgrade existing configurations (see [Configuration Upgrades](https://github.com/FoelliX/AQL-System/wiki/Configuration_Upgrades))!

### 1. Features
BREW 1.2.0 allows to automatically determine or specify features for certain benchmark cases.
This way tools can be choosen more selectively based on a tool's priority to handle certain features.  
![Run](https://raw.githubusercontent.com/wiki/FoelliX/BREW/images/features.png)

*Example*: The following configuration holds two artificial tools, namely `AwesomeDroid` and `LameDroid`.
```xml
<tool name="AwesomeDroid" version="1">
	<priority>1</priority>
	<priority feature="Awesome">3</priority>
	...
</tool>
<tool name="LameDroid" version="1">
	<priority>2</priority>
	...
</tool>
```
For arbitrary benchmark cases `LameDroid` has the highest priority (`2`).
For benchmark cases with the associated `Awesome` feature assigned `AwesomeDroid` has the highest priority (`3`) and will be selected.

### 2. Rules
The same features can be used to activate (query transformation) rules for certain benchmark cases.
These rules are loaded from an XML file.
The structure of such a file is defined through the [rules.xsd](https://github.com/FoelliX/BREW/blob/master/rules.xsd) schema.
The launchparameter `-rules X` can be used to load rules from file `X`.

Inside any rule the following variables can be used:

| Variable 		| Meaning		 																										|
| ------------- | --------------------------------------------------------------------------------------------------------------------- |
| %QUERY% 		| The original query before applying the rule without question mark, if the original query ends with a question mark	|
| %FILE_i% 		| File number i (i in [1, n]) from the original query 																	|
| %FEATURE_i% 	| Feature number i (i in [1, n]) from the original query 																|
| %FEATURES% 	| All features from the original query 																					|

*Example*: Let us consider the following query `Flows IN App('AwesomeApp.apk') FEATURING 'Awesome' ?`.  
With the rule-set below in place, it gets transformed to `FILTER [ Flows IN App('AwesomeApp.apk') FEATURING 'Awesome' ? ]` since only the rule with the highest priority is applied.

```xml
<rules>
	<rule always="true">
		<priority>1</priority>
		<query>UNIFY [ %QUERY% ?, Permissions IN App('%FILE_1%') ? ]</query>
	</rule>
	<rule always="false">
		<priority feature="Awesome">2</priority>
		<query>FILTER [ %QUERY% ? ]</query>
	</rule>
</rules>
```

The first rule included is always applied (see attribute `always="true"`) independently of the features mentioned in the query.
However, since its priority is only `1` the sencond rule gets applied with a priority of `2` for this query.
