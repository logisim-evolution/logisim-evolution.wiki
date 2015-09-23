To import the project in Eclipse, the following steps have to be followed:
* Clone the repository to a local directory
* Start Eclipse and select "File" -> "New" -> "Project..."
* Select "Java Project from Existing Ant Buildfile"
* Select as Ant buildfile the file "build.xml" that is present in the cloned repository and check the case "Link to the buildfile in the filesystem"
* Go in the directory containing the cloned repository and execute the script "eclipse_fix.sh"