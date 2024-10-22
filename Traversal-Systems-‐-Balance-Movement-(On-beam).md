# Hello! And welcome to the one of the Traversal Series product documentation - **Balance Movement**!
**This is opening of the series, so please don't judge lack of the information at this time, i'm working on this part.**


# 1. Integration into existing project 
### To migrate the system inot existing project, all you need to do is - 
* ### Add the new Object channel for Beam in Collision. Migrate all the content of the Traversal Balance System

![image](https://github.com/user-attachments/assets/7b46e585-b7fd-40e2-af91-44b8796328fa)


![image](https://github.com/user-attachments/assets/c4c0662a-a97f-408f-b974-da2d3bc8b6f8)

* ### Retarget Animation Blueprint (and add standart IK virtual bones to the new skeleton)

![image](https://github.com/user-attachments/assets/ca5ef5d2-859f-4d63-9ea7-25124e45ec7f)

![image](https://github.com/user-attachments/assets/bee6448c-2b5f-46ea-a515-d4175dd184a6)


**The bones are: calf_l, calf_r ; ik_foot_l, ik_foot_r**

* ### Add Linked Anim Instance (retargeted Anim BP) and BeamWalk slot. 

![image](https://github.com/user-attachments/assets/44299941-d628-4682-96e4-e2cc7772af0c)

* ### Add Balance Component to the Character and make sure to obtain desired inputs from character, here we have demo logic on Event Tick. You can make it on button press. 

![image](https://github.com/user-attachments/assets/7d39ff13-eadc-4503-b253-a5308b5c8405)

### Balance Inputs for Sprint, Crouch and Walk State

![image](https://github.com/user-attachments/assets/3ac442a0-6007-4943-94b1-fe447af3ed2b)

## Attention! You need to set Object Channel to the Beam Channel, this is the most accurate setup for Beam Walking, automatic detection will look clumpsy and unproffesional, tested it multiple times. 

![image](https://github.com/user-attachments/assets/ff97e007-94b8-49db-9f5c-658e7a47192e)

# 2. Beam Component Settings

### If you want to change settings or parameters of the system, you can tweak public parameters in the component. All the neccessary variables has a tooltip description, so you can read what each parameter is doing and do the system work your way. 

![image](https://github.com/user-attachments/assets/606f61fb-f322-4731-bac1-738728332849)

### If you have a Ragdoll physics in your character, you can add Start Ragdoll event at the Hit Event Graph. Start Fall event is currently override the functionality. 

![image](https://github.com/user-attachments/assets/b4d5480a-735e-45c6-830a-1735b88ca46d)


# 3. Main Graphs

### The system utilize OnCharacterMovement_Update event instead of Event Tick. It means that it's only triggers when movement is started(updated). See more at https://dev.epicgames.com/documentation/en-us/unreal-engine/BlueprintAPI/Character/OnCharacterMovementUpdated?application_version=5.4

### It is way more optimized way to have a complex movement system, also Character Movement Update has network prediction, so it replicate the movement to the clients automatically. 

### Animation Blueprint uses Event Dispatchers and Thread Safe Calls to obtain data from the Component, so it does not reference to the Anim Instance. Make all the system organizable, clean and functionable. 

![image](https://github.com/user-attachments/assets/d172d8b4-2209-4963-ac0f-aa63ea26e3b4)
