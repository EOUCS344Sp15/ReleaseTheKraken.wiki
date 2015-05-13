In order to set up the project, a number of steps have to be done. You need a GitHub account and NetBeans for this.

1. Download the "Gradle Support" plugin for NetBeans.  This allows NetBeans to see the project, and run the various automated tasks. To download the plugin:
    - Click Tools > Plugins
    - Click on the Available Plugins tab
    - Find or search for "Gradle Support" (NOT Gradle JavaEE support)
    - Install that plugin by clicking the install button, and going through the prompts that follow.

2. Clone the project in NetBeans.  To do this:
    - Click Team > Git > Clone
    - Enter the repository URL: https://github.com/EOUCS344Sp15/ReleaseTheKraken.git
    - Enter your GitHub username and password in the fields
    - Choose a project location and finally clone it

3. Once the project is cloned, Gradle will set up the project for you, downloading the required libraries automatically.  This can take some time.  You can see the progress in the bottom right.

4. Once everything is done downloading, you can expand the ReleaseTheKraken project, click Subprojects, and double click the core and desktop projects.  Desktop is the desktop launcher, while core is the actual game code.

5. You can now expand all of the packages to see the Java files.  Now, right click the Dependencies folder for both core and desktop, and click Download Sources.

6. Click Run > Set Main Project > desktop.

7. Select the ReleaseTheKraken project, and then click Team > Repository > Open Configuration.  Now add these lines:
```
[user]
        name = yourUsername
        email = yourEmail
```

 8 . Try to run the project.  It should run now.  

