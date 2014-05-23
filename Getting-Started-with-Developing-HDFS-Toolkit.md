## Getting Started at the Command-Line
To get started with developing the HDFS toolkit.

1. Clone the repository to your local file system.
1. Install Maven
1. Once Maven is installed, export M2_HOME="Mavin_Install_Location"
1. Go to the root of the toolkit (com.ibm.streamsx.hdfs)
1. Type "ant"

This will invoke the Ant Build.  build.xml will in turn invoke Maven to download all dependencies required for Kafka.  MQTT dependencies are already included as part of the toolkit.  Once the dependencies are downloaded, build.xml will proceed to build the java files and call spl-make-toolkit.

## Getting Started with Streams Studio

Note:  Make sure Ant and Maven are installed in your remote host.

To import this toolkit project into Streams Studio:

1. Install "Egit" into Streams Studio  (https://www.eclipse.org/egit/)
1. In the Git Repositories View, click on the "Clone a Git Repository" button
1. After the repository is cloned, follow the dialog to import existing project into your workspace.
1. You will not have the dependencies needed for Studio to build the project correctly.  Go to the command line and to the root of the toolkit project.
1. Type "ant maven-deps" - to kick off a build at the command line for the first time.  This will get all the dependencies downloaded.
1. Refresh your project in Streams Studio to get all the jar files included in your workspace
1. Build the com.ibm.streamsx.hdfs toolkit project in Studio - The build should be successful at this point.

## Getting Started with Streams Studio on Windows

Note:  Make sure Ant and Maven are installed in your remote host.

You can set up remote development on Windows.

To import this toolkit project into Streams Studio on Windows:

1. Install "Egit" into Streams Studio  (https://www.eclipse.org/egit/)
1. In the Git Repositories View, click on the "Clone a Git Repitory" button
1. After the repository is cloned, follow the dialog to import existing project into your workspace.
1. Select the toolkit project, Right click -> Copy project to remote host - This will copy the project to the remote Linux host where actual compilation needs to happen.
1. You will not have the dependencies needed for Studio to build the project correctly at this point.  Open a command prompt to the remote Linux host.
1. Go to the root directory of the toolkit project
1. Type "ant maven-deps" - to kick off the ant build that pulls in all the necessary dependencies.
1. In Streams Studio on Windows, select the "opt" folder under the toolkit project.  Right click -> Remote Reconciler -> Pull from (remote host) <project name> - This action will pull all the jar files from your remote Linux host to your Windows machine.
1. Build the com.ibm.streamsx.hdfs toolkit project in Studio - The build should be successful at this point.



