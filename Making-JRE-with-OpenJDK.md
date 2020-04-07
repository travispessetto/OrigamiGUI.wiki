# Making JRE with SapMachine/OpenJDK

We can package a trimmed down JRE with our application. Make sure to download OpenJDK with JMODS.  To do this we run the following command:

```bat
jlink.exe -p C:\openjfx-11.0.2_windows-x64_bin-jmods\javafx-jmods-11.0.2 --add-modules=javafx.base,javafx.controls,javafx.fxml,javafx.graphics,javafx.media,javafx.swing,javafx.web,jdk.crypto.ec --output jre
```