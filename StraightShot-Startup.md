### (Intellij) If FXMLLoader exception or JavaFX runtime error:
Go to Run -> Edit Configurations. On the VM options line put:       
-p "C:**[your path to]**\javafx-sdk-12.0.2\lib" --add-modules javafx.controls,javafx.graphics,javafx.base,javafx.fxml       
Press apply and the program should run now.