# 1. Integration into existing project 
### Enable Motion Warping plugin in the new project
![image](https://github.com/user-attachments/assets/d74315ed-d86a-4558-8dbc-c11705d5bf01)
* ### Add Dynamic Climb and Vault to the Project
* ### Add Traversal Dynamic Vault Climb Component to the Character
![image](https://github.com/user-attachments/assets/d7a6ffb9-9096-4125-bfe0-21d40c9c0688)
* ### Inside the Traversal_MainComponent change the IA_Move to your own Input Action
![image](https://github.com/user-attachments/assets/fd8f706b-7651-496a-99b8-a4f65ef7ea33)
![image](https://github.com/user-attachments/assets/1246303e-a0e9-4e9c-9fbc-c2cf023cad89)

* ### You also need to update the Jump input within the Traversal_DynamicVault component, as this is the value used to determine whether a jump has been initiated.
![image](https://github.com/user-attachments/assets/80b93c98-738c-4b60-8dc8-1634dc61d37c)


* ### If Auto-Vault or Mantle is enabled, everything should already work as expected. However, if not, you can add the 'Try Take Traversal Action' function to the jump input. If it does not succeed, then ->>
![image](https://github.com/user-attachments/assets/8fcf4958-7940-4aa2-8249-9d760b3f404d)

* ### Currently, system adds **Motion Warping** to the character in **ReceiveBeginPlay**. You can remove this initialization and instead add Motion Warping manually.
![image](https://github.com/user-attachments/assets/90ef9757-d0df-4f40-8576-60ff8cb0d427)

# 2. Data Assets and Custom Data
* ### You can either add new data assets or modify existing ones.
![image](https://github.com/user-attachments/assets/0f97526b-1c5f-4389-9fc8-5b3994c2f658)

* ### Each action has a range setup and a motion warping setup, which you can configure for each animation (e.g., speed for the run or stand animations). 
![image](https://github.com/user-attachments/assets/00dd23cd-5347-4b4b-8f43-c85d75107ea9)

* ### Each Value can be Exclusive, Inclusive or Open
![image](https://github.com/user-attachments/assets/803cc62f-9de2-4e32-9c89-bed46463e786)

* ### If needed, you can use different animations for different directions, such as for vaulting.
![image](https://github.com/user-attachments/assets/0f5f2b29-12b0-49e7-8fe4-827bef285372)
* ### You can also configure the position for each height range. If you set both the minimum and maximum height range, it will use the low and high position values for the montage. This is particularly useful if you want to climb specific heights, like 1.5m or 1.7m. 
* ### Finally, you can configure each montage with motion warping windows and apply specific values from the offset local space. Each data asset can contain multiple montages, with separate data for each one.
![image](https://github.com/user-attachments/assets/00211430-34a4-490a-b660-add54f7dd376)
![image](https://github.com/user-attachments/assets/b94a3ddd-9a48-4e8f-847f-9b356a83dbbd)

