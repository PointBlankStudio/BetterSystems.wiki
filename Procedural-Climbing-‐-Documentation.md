# Hello! And welcome to the Procedural Climbing System Documentation!
Note: Procedural Climbing System will not be included in any Traversal Series bundle or pack. This is Standalone project.
Note 2: Somehow, this system is not working correctly(a lot of jiggles) in the Game Animation Sample project, i'll try my best after final/update release of the GASP. 

# 1. Integration into existing project
### To migrate the system into an existing project, all you need to do is -
* Import the asset
* Add Procedural Climbing Component to your Character

![image](https://github.com/user-attachments/assets/7de9e226-07e3-44d1-a0cf-77a2e98ef757)

* Call Get Desired Inputs function to obtain inputs from character where you like(On Tick or on Input pressed)

![image](https://github.com/user-attachments/assets/79b5622e-98fd-49bc-99bb-99002ba50b31)

* Add this Logic to determine when to Start Climbing, it's usually on Blueprint Update Animation or Thread Safe Update

![image](https://github.com/user-attachments/assets/9da3e590-0a82-47e4-b359-195465da53f8)

* And finally add Linked Anim Instance to the Anim Graph, like this: 

![image](https://github.com/user-attachments/assets/b5a893b9-a66b-4245-8eb9-9e27e9904e91)

## Note: In UE5.4 the Procedural Climbing and Control Rig will be working on the UE5 mannequin without retargeting, so it will be easy to migrate.

## Now to test the System you need to add or use Climable Points. Climable points could be everything that has tag "ClimbPoint" on it, so usually it does not correlate with Size or Position. 
Example: 
![image](https://github.com/user-attachments/assets/97bb083d-f3db-4ff7-8d28-6bb4c6b37cde)

# 2. Make Ledges
### You can change the tag name required for climable point in the component detals:
![image](https://github.com/user-attachments/assets/04360ee0-9fcc-4c01-a696-46f191295c85)

![image](https://github.com/user-attachments/assets/e77663a5-2212-418e-bccf-0ae5564c37d2)


### Dynamic points(movable) are also available for the Climb, you need to determine that object is dynamic via specific tag:
![image](https://github.com/user-attachments/assets/bf6fab88-9d0c-489e-b15e-f4fc11d8bb4b)


### All the core logic is located in the ReceiveTick function:

![image](https://github.com/user-attachments/assets/4f88b0a4-38ee-48fe-8132-32b1fc6efbbc)

### The System uses these two main poses to initialize the Control Rig and Idle state. So all Limbs movement and Body Transform will be taken from these poses:

![image](https://github.com/user-attachments/assets/7e124f86-3058-4bbc-8419-7ed7fa0f3b1d)

### Free Hang state uses Physics Control for Legs:

![image](https://github.com/user-attachments/assets/2aedba64-ce41-402f-8e75-c7332a3aa257)

### Anim Graph receive information from main component variables via Property Access:

![image](https://github.com/user-attachments/assets/4a93bcbf-32f5-48c7-a647-49180456e82f)

