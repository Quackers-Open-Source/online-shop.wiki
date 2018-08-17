## Quackers Online Shop - Project Setup Guide

### I. Local Setup

 #### 1. Pre-requisites

To have the best development experience, the following must be met:

 - Java 8 - http://openjdk.java.net/projects/jdk8/ (and `JAVA_HOME` - must be properly set. Test that outputs from `echo $JAVA_HOME` and `java -version` are one and same)
 - Git - https://git-scm.com/
 - Hybris: Please download a version >=6.5.0.11 from official SAP Software Download Center, at this [locatio](https://support.sap.com/en/my-support/software-downloads.html)[n.](https://mega.nz/#F!4Gxz3JjL)
 - Your favorite IDE ([IntelliJ IDEA](https://www.jetbrains.com/idea/download/#section=mac) or [Eclipse](http://www.eclipse.org/downloads/) recommended)
 - Code Style
    - **IntelliJ IDEA**
      Steps:
    - 1. Download the `intellij-java-google-style.xml` file from the <http://code.google.com/p/google-styleguide/> repo.
      2. Go into `Preferences -> Editor -> Code Style`. Click on `Manage`(cog wheel icon) and import the downloaded Style Settings file at Step 1.
      3. Select `GoogleStyle` as new coding style.
 - Hybris Integration Plugin: for [IntelliJ IDEA](https://plugins.jetbrains.com/plugin/7525-hybris-integration) or [Eclipse](https://marketplace.eclipse.org/content/sap-hybris-commerce-development-tools-eclipse)
 - Docker and Docker Compose: install using instructions at https://docs.docker.com/install/#supported-platforms 



 #### 2. Checkout the Project and unarchive Hybris 

Steps:

  1. `fork` the project at: https://github.com/Quackers-Open-Source/online-shop
  2. `git clone` repository _from your Fork_. 
  3. Unzip `hybris-commerce...zip` archive into cloned repository folder.



 #### 3. Configure your Local Environment: 

Steps:

1. Create symbolic link pointing to `/full/path/to/repo/configuration/local/config` for `hybris/config`:

   `cd /full/path/to/repo && ln -s /full/path/to/repo/configuration/local/config hybris/config` (on Windows 10 and above, use `MkLink -D` utility)

2. Create a `local-env.properties` and define preferred Database credentials.

3. Edit your `/etc/hosts` and add the following: `TODO`

4. Navigate into `hybris/bin/platform`and run `. ./setantenv.sh` followed by `ant clean all`.

5. Navigate to repository root and run `./start.sh` (tail startup log using provided info).

6. In your browser, navigate to: TODO

7. If all good at previous step, import project in your IDE and have fun developing!



####II. Troubleshooting

####1. Hybris

#### Issue #1:

 `ant clean all` fails with `error=2, No such file or directory` error related to `smartedit`.

##### Details:

After running: `ant clean all  ` at some point the following error will appear in the build output log:

`.../hybris/bin/ext-content/npmancillary/buildcallbacks.xml:287: Execute failed: java.io.IOException: Cannot run program ".../hybris/bin/ext-content/npmancillary/resources/npm/node_modules/.bin/grunt" (in directory ".../hybris/bin/ext-content/smartedit"): error=2, No such file or directory`

#####Fix/Workaround:

Full path to the Hybris installation directory must not contain any space characters. Replace any spaces with `-` (minus) signs and try again.



#### 2. IDE Support

Please visit the official [Hybris Wiki IDE Integration documentation](https://wiki.hybris.com/display/hybrisALF/IDE).