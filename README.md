| Clean Lifecycle                  | Default Lifecycle                            |
| -------------------------------- | -------------------------------------------- |
| Deletes `target/` directory      | Generates `target/` directory                |
| Removes old build artifacts      | Creates new build artifacts                  |
| Prepares project for fresh build | Performs actual build process                |
| Does not compile code            | Compiles and packages code                   |
| Command: `mvn clean`             | Commands: `mvn compile`, `mvn package`, etc. |

1️⃣ Clean Lifecycle

The Clean Lifecycle is responsible for removing previously generated build artifacts.

Command:
mvn clean

Purpose:

Deletes the target/ directory

Removes compiled .class files

Removes generated .jar or .war files

Ensures a fresh build environment

2️⃣ Default Lifecycle

The Default Lifecycle handles the actual build and deployment process of the project.

Common Commands:
mvn compile
mvn package
mvn install
mvn deploy

Important Phases:
Phase	    Function
validate	Validates project structure
compile	  Compiles source code
test	    Runs test cases
package	  Creates JAR/WAR file
install	  Installs artifact to local repository
deploy	  Deploys artifact to remote repository
