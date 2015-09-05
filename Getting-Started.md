## **Requirements**
## **Installation**
Per-compiled packages can be downloaded from the [project release page](https://github.com/cheng-li/pyramid/releases). After decompressing the downloaded file, you will see a directory named pyramid (with some version number). Move into the directory and type 

`./pyramid welcome config/welcome.properties`
## **Usage**
All commands are in the following format:

`./pyramid <app_name> <properties_file>`

The `<app_name>` is case-insensitive.

The `<properties_file>` can be specified by either an absolute or a relative path.

Example: 

`./pyramid welcome config/welcome.properties`

or

`./pyramid app1 config/app1.properties`
## **Building from Source**
Pyramid uses [Maven](https://maven.apache.org/) for its build system.

In order to compile and package the project, simply run the `mvn clean package -DskipTests` command in the cloned directory. The compressed package will be created under the target/releases directory. Just decompress either the .zip file or the .tar.gz file and you are done.