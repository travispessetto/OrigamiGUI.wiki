Welcome to the OrigamiGUI wiki!

# Developer Resources

* [Making an SDK with SapMachine/OpenJDK](making-sdk-with-openjdk)


Creating App file for MAC:

```sh
javapackager -deploy -Bruntime="${JAVA_HOME}" \
-native image \
-outdir release \ -outfile OrigamiSMTP.app \
-srcdir . \
-srcfiles origami-smtp.jar \
-appclass application.console.OrigamiGUI \
-name "OrigamiSMTP" -title "Origami SMTP"
```