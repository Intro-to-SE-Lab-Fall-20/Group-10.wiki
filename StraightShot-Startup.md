### (Intellij) If FXMLLoader exception or JavaFX runtime error:
Go to Run -> Edit Configurations. On the VM options line put:       
-p "C:\\**[your path to]**\javafx-sdk-12.0.2\lib" --add-modules javafx.controls,javafx.graphics,javafx.base,javafx.fxml       
Press apply and the program should run now.      
### (Intellij) If javafx imports are not working:      
1. Right click on project name and scroll down to "Open Module Settings"      
2. Click on libraries on the left        
3. Click the plus sign inside Jars library      
4. Find the path to "\JavaFX\**[your javafx sdk]**\lib"         
5. Select all .jar files (Do not include src.zip)     
6. Click apply and the import statements should no longer be red