1. Download the source code from [https://github.com/IPGPTP/DroidPrint/archive/master.zip](https://github.com/IPGPTP/DroidPrint/archive/master.zip).
2. Unzip the source code into the root of your project folder.
3. Rename the folder from "DroidPrint-master" to "DroidPrint"
4. Insert the following into your settings.gradle file (Located in the root directory of your app source) in your project at the end of the the 'include' line:

        ':droidprint'

5. Add the following new line into the same settings.gradle file in your project:

        project(':droidprint').projectDir = new File('./DroidPrint/mobileprintsdk')

    As a result, it should look something like this:

        include ':app', ':droidprint'
        project(':droidprint').projectDir = new File('./DroidPrint/mobileprintsdk')
        
    Make sure that './DroidPrint/app' directory is pointing to the correct location. 

6. You must also include the project in the dependencies section of your build.gradle file (Located in the app directory of your source code):

        compile project(':droidprint')