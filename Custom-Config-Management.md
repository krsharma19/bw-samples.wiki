# Connecting with Custom Config Management Server in BWCE
Open the Bussiness Works (BW) studio. Go to file and select the plug-in project from the list. Provide it a suitable name e.g. **com.tibco.bwce.profile.sample** in this case. After the project is created successfully, right click on the src folder of the project to create a new package e.g. com.tibco.bwce.profile.sample and right-click on this package to create a new Java class e.g. **CustomConfigManagement** with the main method. Import **com.tibco.bwce.profile.resolver** package in this class and write the custom config management code here with the help of the helper class.

[[images/CustomConfigSample.PNG]]

The helper class that is provided in the package com.tibco.bwce.profile.resolver for the users is called **ProfileResolverHelper**.
This class has two methods: 
* **getKeysForConfig()** 
* **replaceProfileValues()**

The first method **getKeysForConfig()** returns a list of type string to the calling function.
* This list consists of all the keys that are required to be fetched by the user from the custom config management server.
* These keys are fetched from the **bw.substvar** file.
* The keys in the bw.substvar file are set through the profile created by the user in the properties section of the BW application in the studio.

Use getKeysForConfig() method to get a list of the required keys whose corresponding values are required to be fetched from the custom config management server. Write code for connecting to the custom config management server in the new main class (i.e CustomConfigManagement) and fetch the values for the corresponding keys collected using the method getKeysForConfig().

The second method **replaceProfileValues()** accepts a Map of type <String, Value> and has a void return type.
* Import the static class **Value** and enum **Type** from the package com.tibco.bwce.profile.resolver in the new class i.e. CustomConfigManagement in this case.
* The type of Value in the method replaceProfileValues() is defined by the Value class in the package com.tibco.bwce.profile.resolver
* The enum Type defined in the package com.tibco.bwce.profile.resolver defines three Type of values: ENV, SYSPROP and APPCONFIG where ENV means that the value is an environment variable, SYSPROP means the value is a system property and APPCONFIG  means that the value is an application configuration.
*	The static class Value has two reference variables called **value** and **type** that are used to define the value and its corresponding type (as mentioned above in enum).
* The keys and their corresponding values fetched from the custom config server are given to this method as input.
* This method is used to replace the values of the corresponding keys in the final bw.substvar file that is used to provide the profile values to the BW application.

The values of the keys to be fetched are hardcoded in this sample and will be replaced by the user values fetched from the custom config server.
