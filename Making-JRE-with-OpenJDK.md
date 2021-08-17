# Making JRE with SapMachine/OpenJDK

I was able to make a working JRE with the following command using sapmachine 16

```bat
jlink.exe --no-header-files --no-man-pages  --module-path C:\Users\travis.pessetto\Downloads\javafx-jmods-16 --add-modules java.base,java.desktop,java.scripting,java.xml,javafx.base,javafx.graphics,javafx.fxml,javafx.controls,javafx.web,javafx.media,javafx.swing,jdk.unsupported --bind-services  --output java-runtime
```

[jmods](https://gluonhq.com/products/javafx/)
[sapmachine](https://sap.github.io/SapMachine/)

I found the dependencies using:

```bat
```