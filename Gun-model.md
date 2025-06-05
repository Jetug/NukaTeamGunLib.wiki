# Setting up the workspace
The first thing you need to do is download [Blockbench](https://www.blockbench.net/downloads).

Then you need to install the AzureLib plugin. To do this in Blockbench you need to:
 1) open the **File** menu in the top left corner
 2) select **Plugins...** to open the built-in plugin browser
 3) search for the plugin: **AzureLib Animator**
 4) press the **Install** button on the right-hand side

![plugin1](https://github.com/user-attachments/assets/a04c5caa-c31f-4bae-8ea7-5a025e3d62ea)
![plugin2](https://github.com/user-attachments/assets/70ab98f1-2d36-4f91-9c04-69ea831f3a34)

# Creating a model
Now you can start making your model
1) Create a new AzureLib modlel: File->New->Azurelib Animated Model

![model1](https://github.com/user-attachments/assets/908ad94a-3840-4c6e-8bd6-59686c6486f2)

2) Create your weapon model

![model5](https://github.com/user-attachments/assets/7dee1c5b-e55f-4358-bb1a-a1a95ace07ac )

3) Model attachments if your weapon needs them. Each attachment should be in a separate group.

![image](https://github.com/user-attachments/assets/61dcf09a-6d27-4499-8acf-29d03a7cb9d4)

4) Create a texture

![texture1](https://github.com/user-attachments/assets/d1ac7ff5-4e4d-4ece-bca7-cb4693f6f256)

5) You can make a glowing layer for your weapon. Just create a separate texture and add _glowmask at the end of its name.

![image](https://github.com/user-attachments/assets/bc17f6e4-f5e6-4947-a1aa-7f33432a0ca1)

6) Add arms, you will need them for animating. You can copy them from one of the example models at the end of this page.

![arms1](https://github.com/user-attachments/assets/65179e48-52a2-4e8a-9294-25aeb22690e5)

7) Setup your weapon displays

![model3](https://github.com/user-attachments/assets/7dfb4479-0e31-42d5-965a-5480c0842c4a)

# Exporting the model
1) Save textures

![image](https://github.com/user-attachments/assets/1f63340f-595d-4e70-9260-c8aa45004bfe)

2) Export weapon model: File->Export->Export Azurelib .geo Model 

![model2](https://github.com/user-attachments/assets/68112c3a-a704-4bc1-9950-dd326de60c5d)

3) Export display settings: File->Export->Export Azurelib Display Settings

![model4](https://github.com/user-attachments/assets/ffffe492-d2dc-4eba-904f-5cc68d146899)

# Example
You can use [these models](https://github.com/Jetug/NTGL-Example-Guns) as an example: 