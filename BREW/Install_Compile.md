# Install
To simply install BREW you must
- download the current release: [here](https://github.com/FoelliX/BREW/releases)
- and unzip it
- done!

For a *hello world* like tutorial follow the [runthrough tutorial](Runthrough).

# Compile
To compile BREW by yourself follow these steps:
- Clone the repository
- Edit the `pom.xml`
  - Replace the AQL-System dependency with the following:
```xml
<dependency>
		<groupId>de.foellix</groupId>
		<artifactId>AQL-System</artifactId>
		<version>1.1.1</version>
</dependency>
```
- Build the Maven project by:
```bash
cd /path/to/project/BREW
mvn
```