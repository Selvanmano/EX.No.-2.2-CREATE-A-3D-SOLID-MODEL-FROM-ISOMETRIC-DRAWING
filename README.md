# EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date : 15.10.26

## AIM: 

To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload
   
## Procedure:
Step 1: Modeling the Base Plate 
1. Open Autodesk Fusion 360 and create a new design, 
2. Click on Create Sketch and select the XY Plane (Top Plane). 
3. Use the Slot tool (or draw two cirdes of radius R18 connected by lines) to create the base 
plate profile with an overall length/width of 56 mm.
4. Inside the circular ends, sketch two concentric cirdes, each with a diameter of $16 mm
 <img width="372" height="367" alt="image" src="https://github.com/user-attachments/assets/6b77773f-1b15-4150-963d-dc05bc701fd4" />
<img width="463" height="321" alt="image" src="https://github.com/user-attachments/assets/a7fe8fec-edb1-4ac1-96be-8d9fbbe499d2" />
5. Click Finish Sketch. 
6. Press E (Extrude), select the base profile (excluding the holes), and extrude it upwards by 8 
mm to form the base plate. 
<img width="250" height="316" alt="image" src="https://github.com/user-attachments/assets/0a1e0497-6a4e-4ac8-9aa2-c9dca07e1227" />
<img width="480" height="348" alt="image" src="https://github.com/user-attachments/assets/ae4c7fbf-40a0-4677-b82f-e2995bc79736" />
Step 3: Modeling the Vertical Column and Applying Chamfer (Two Distances Mode) 
1. Select the top face of the base plate and click Create Sketch. 
2. Draw a rectangle for the vertical column with a width of 40 mm positioned centrally, extending 
up to a height/depth reference of 32 mm. 
<img width="481" height="250" alt="image" src="https://github.com/user-attachments/assets/ae4f8692-d40f-43e9-ad27-832f6f2ab2ae" />
3. Click Finish Sketch. 
4. Press E (Extrude), select the rectangular profile, and extrude it upwards by 32 mm. 
5. Apply Chamfer in Two Distances Mode: 
Go to the top toolbar and navigate to Modify > Chamfer. 
Click on the specific edge(s) of the vertical column where the chamfer needs to be applied. 
0 In the Chamfer dialog box, change the Type dropdown selection from Equal Distance to Two 
Distances. 
Enter the required Distance 1 and Distance 2 values according to your specification, and click 
OK.
<img width="398" height="347" alt="image" src="https://github.com/user-attachments/assets/acad7138-84ec-4991-8359-44f50a01bbc5" />
<img width="485" height="477" alt="image" src="https://github.com/user-attachments/assets/487cdc28-3100-47a0-98f5-0d9a9c45453b" />
Step 4: Modeling the Horizontal Extension Arm 
1. Select the front vertical face of the column and click Create Sketch. 
2. Draw the extension arm profile with a width of 32 mm and a thickness of 10 mm, extending 
outward by 32 mm.
<img width="481" height="527" alt="image" src="https://github.com/user-attachments/assets/ae801cd7-c106-44db-8682-9a5c457b6f42" />
3. Click Finish Sketch. 
4. Press E (Extrude), select the profile, and extrude it to form the connecting arm.
<img width="480" height="340" alt="image" src="https://github.com/user-attachments/assets/f0a20af6-d5b0-4857-ae4d-ae38448431e4" />
Step 5: Modeling the Top Cylindrical Boss and Through-Hole 
1. Select the top face of the horizontal extension arm and dick Create Sketch. 
2. Draw a cirde with a diameter of $30 mm. 
3. Click Finish Sketch, press E (Extrude), and extrude it upwards by 10 mm to form the 
cylindrical boss. 
4. Select the top face of this newly created cylinder and dick Create Sketch. 
5. Draw a concentric inner circle with a diameter of $20 mm.
<img width="480" height="367" alt="image" src="https://github.com/user-attachments/assets/a6259d33-d820-4bb3-876e-4d36b739b38b" />
6. Click Finish Sketch, press E (Extrude), and drag the profile downward through the component 
to create the through-hole (Cut operation).
<img width="488" height="397" alt="image" src="https://github.com/user-attachments/assets/c53e5029-83ea-4f6a-b3d3-01f2b76bcfb9" />
Output:
<img width="472" height="467" alt="image" src="https://github.com/user-attachments/assets/72f36e10-f6c6-4629-839c-f32849b5658c" />
<img width="762" height="513" alt="image" src="https://github.com/user-attachments/assets/dbf2a00a-a2e9-4612-b030-1c34bd913774" />
## RESULT: 
Thus, the 3D model is created from given isometric drawing.


