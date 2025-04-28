# 1. Integration into existing project 
### Enable Motion Warping plugin in the new project
![image](https://github.com/user-attachments/assets/d74315ed-d86a-4558-8dbc-c11705d5bf01)
* ### Add Dynamic Climb and Vault to the Project
* ### Add Traversal Dynamic Vault Climb Component to the Character
![image](https://github.com/user-attachments/assets/d7a6ffb9-9096-4125-bfe0-21d40c9c0688)
* ### Inside the Traversal_MainComponent change the IA_Move to your own Input Action
![image](https://github.com/user-attachments/assets/fd8f706b-7651-496a-99b8-a4f65ef7ea33)
![image](https://github.com/user-attachments/assets/1246303e-a0e9-4e9c-9fbc-c2cf023cad89)

* ### If Auto-Vault or Mantle enabled, all should work fine alraedy, but if not, you can add Try Take Traversal Action function to jump and if not Success ->
![image](https://github.com/user-attachments/assets/8fcf4958-7940-4aa2-8249-9d760b3f404d)

* ### Currently, Component adds Motion Warping to the Character in ReceiveBeginPlay - you can delete it and add Motion Warping manually.
![image](https://github.com/user-attachments/assets/90ef9757-d0df-4f40-8576-60ff8cb0d427)

