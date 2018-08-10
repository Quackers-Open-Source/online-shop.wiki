## Quackers Online Shop - Project Setup

### I. Setup

 #### 1. Pre-requisites:

 - Java 8 - http://openjdk.java.net/projects/jdk8/

 - Git - https://git-scm.com/

 - Hybris: Please download version 6.5.11 from [here](https://mega.nz/#F!4Gxz3JjL).

 - Your favorite IDE ([IntelliJ IDEA](https://www.jetbrains.com/idea/download/#section=mac) or [Eclipse](http://www.eclipse.org/downloads/) recommended)

 - Code Style - IntelliJ IDEA

   Steps:

   1. Download the `intellij-java-google-style.xml` file from the <http://code.google.com/p/google-styleguide/> repo.
   2. Download it and go into `Preferences -> Editor -> Code Style`. Click on `Manage`(cog wheel icon) and import the downloaded Style Setting file at step 1.
   3.  Select `GoogleStyle` as new coding style.

 - Hybris Integration Plugin: [IntelliJ IDEA](https://plugins.jetbrains.com/plugin/7525-hybris-integration) or [Eclipse](https://marketplace.eclipse.org/content/sap-hybris-commerce-development-tools-eclipse)



 #### 2. Checkout the project 

 1. `fork` the project at: https://github.com/Quackers-Open-Source/online-shop
 2. `git clone` it _from your Fork_. 



 #### 3. Configure your local environment: 

Prerequisites:

`JAVA_HOME` - must be set (test that `echo $JAVA_HOME` and `java -version` are one and same).

Steps:

1. `git clone` forked repo.

2. Unzip hybris archive to cloned repositoy folder.

3. Create symbolic link to /full/path/to/repo/configuration/local/config in hybris/config:

   `ln -s /full/path/to/repo/configuration/local/config hybris/config`

4. `ant clean all` && `ant initialize`.

5. `./hybrisserver.sh run`.

6. If all good at step 5, import project in your chosen IDE.



Troubleshooting:



1. Issue: `ant clean all` fails with `error=2, No such file or directory` error related to `smartedit`.



Details:

After running: `ant clean all  ` at some point the following error will appear in the build output log:

`.../hybris/bin/ext-content/npmancillary/buildcallbacks.xml:287: Execute failed: java.io.IOException: Cannot run program ".../hybris/bin/ext-content/npmancillary/resources/npm/node_modules/.bin/grunt" (in directory ".../hybris/bin/ext-content/smartedit"): error=2, No such file or directory`



Fix/Workaround:

Full path name to the Hybris installation must not contain any spaces. Replace any spaces with `-` (minus) signs.

### II. Troubleshooting

#### 1. IDE Support

Please visit the official [Hybris Wiki IDE Integration documentation](https://wiki.hybris.com/display/hybrisALF/IDE).