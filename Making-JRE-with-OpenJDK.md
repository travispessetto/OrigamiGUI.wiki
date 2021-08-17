# Making JRE with SapMachine/OpenJDK

I was able to make a working JRE with the following command using sapmachine 16

```bat
jlink.exe --no-header-files --no-man-pages  --module-path C:\Users\travis.pessetto\Downloads\javafx-jmods-16 --add-modules java.base,java.desktop,java.scripting,java.xml,javafx.base,javafx.graphics,javafx.fxml,javafx.controls,javafx.web,javafx.media,javafx.swing,jdk.unsupported --bind-services  --output java-runtime
```

[jmods](https://gluonhq.com/products/javafx/)
[sapmachine](https://sap.github.io/SapMachine/)

I found the dependencies using:

```bat
jdeps.exe --class-path="C:\Users\travis.pessetto\Downloads\sapmachine-jdk-11.0.12\libs" --module-path "C:\Program Files (x86)\Origami SMTP\javafx-sdk-11.0.2\lib" --add-modules javafx.base,javafx.graphics --list-deps "C:\Program Files (x86)\Origami SMTP\OrigamiGUI-1.13.0.jar"
```

Which gave me the following

```bat
   java.base
   java.desktop
   java.xml
   javafx.base/com.sun.javafx
   javafx.base/com.sun.javafx.beans
   javafx.base/com.sun.javafx.binding
   javafx.base/com.sun.javafx.collections
   javafx.base/com.sun.javafx.event
   javafx.base/com.sun.javafx.logging
   javafx.base/com.sun.javafx.property
   javafx.base/com.sun.javafx.runtime
   javafx.graphics/com.sun.javafx.application
   javafx.graphics/com.sun.javafx.css
   javafx.graphics/com.sun.javafx.geom
   javafx.graphics/com.sun.javafx.geom.transform
   javafx.graphics/com.sun.javafx.menu
   javafx.graphics/com.sun.javafx.scene
   javafx.graphics/com.sun.javafx.scene.input
   javafx.graphics/com.sun.javafx.scene.layout
   javafx.graphics/com.sun.javafx.scene.text
   javafx.graphics/com.sun.javafx.scene.traversal
   javafx.graphics/com.sun.javafx.stage
   javafx.graphics/com.sun.javafx.tk
   javafx.graphics/com.sun.javafx.util
   jdk.unsupported
```

I did jdeps again using the following:

```bat
jdeps.exe --class-path="C:\Users\travis.pessetto\Downloads\sapmachine-jdk-11.0.12\libs" --module-path "C:\Program Files (x86)\Origami SMTP\javafx-sdk-11.0.2\lib" --add-modules javafx.base,javafx.graphics,javafx.fxml,javafx.swing,javafx.controls --list-deps "C:\Program Files (x86)\Origami SMTP\OrigamiGUI-1.13.0.jar"
```

So that is how I got all that were not JavaFX and included all JavaFX libs modules to make sure there wasn't a problem.