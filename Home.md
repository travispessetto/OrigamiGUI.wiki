# Welcome to the OrigamiGUI wiki!

## Developer Resources

* [Making an SDK with SapMachine/OpenJDK](Making-JRE-with-OpenJDK)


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

Creating an AppImage:

- Move target files to Origami_SMTP.AppImage/usr/bin
- Download and extract both JavaFX SDK and SapMachine to the same folder (Origami_SMTP.AppImage/usr/bin)
- Download [AppImageTool](https://github.com/AppImage/AppImageKit/releases)
- Mark AppImageTool as executable (chmod +x appimagetool-x86_64.AppImage)
- From the root source folder run ./appimagetool-x86_64.AppImage Origami_SMTP.AppImage

For more details on creating an AppImage view https://www.youtube.com/watch?v=p8HNTJPIpwY