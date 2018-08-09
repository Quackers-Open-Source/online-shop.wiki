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