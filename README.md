# EX No.6.2.DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE
## DATE: 30-11-2026

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 

With the Align tool, you can line up, space out, or organise chosen 
elements, annotations, tags, and text along a specified axis. In addition, the 
Arrange feature automatically positions your tags tidily around the current 
view. The Autodesk Revit Align plug-in helps you work faster when creating 
detailed drawings that contain many annotations. Simply pick a few 
elements, and the Align tool will organise them for you.


### Derive:

Bring design elements, including Components, Bodies, Sketches, Work 
geometry, Flat patterns, or parameters, into your design from a different 
one. Whenever the source design is modified, the imported elements are 
updated to match.


### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.

Shifts the chosen face, body, sketch, or construction geometry by a set 
distance or angle. Pick the objects you want to change, then enter the 
distance or angle. To relocate the manipulator, use Set Pivot.


## PROCEDURE:

1. Start Autodesk Fusion 360 and navigate to the Create Sketch option. 
Before starting the 3D design, change the workspace from Part 
Design to Hybrid Design.


<img width="401" height="471" alt="image" src="https://github.com/user-attachments/assets/5e4408d2-67ae-4313-8f20-423d6269de50" />

2. Component 1 (Base): Select the Top Plane and click Create Sketch. 
Using the 2-Point Rectangle tool, draw a rectangle measuring 47 mm 
× 50 mm. Apply the dimensions with the Sketch Dimension tool, then 
hit Finish Sketch.

3. Activate the Extrude command, choose the rectangular profile, and 
input 6 mm as the value. Under the Operation option, select New 
Component and click OK. The seat is now complete.


<img width="323" height="475" alt="image" src="https://github.com/user-attachments/assets/68ad54a3-21fa-4a7a-aae2-ffa303731e9c" />

4. Component 2 (Left side – Back Post and Rear Leg): Select the Left 
Plane and click Create Sketch. Using the Line tool, draw the side 
profile of the back post and rear leg as one continuous shape. Apply 
the dimensions indicated in the drawing: 40 mm (leg height), 6 mm 
(width), and 40 mm and 56 mm (back post height).

5. Use the Fillet tool with R2 and R3 to round the upper corners of the 
back post. Click Finish Sketch.


<img width="507" height="568" alt="image" src="https://github.com/user-attachments/assets/464a1785-d212-4e5f-a1f9-2d225a5e76e5" />

6. Activate Extrude, choose the profile, and input 6 mm as the value. 
Select New Component and click OK.


7. Slots: Select the component's inner face and click Create Sketch. 
Draw a 4 mm × 4 mm rectangle positioned 20 mm above the seat. 
Then draw a second 4 mm × 4 mm rectangle 16 mm above the first 
one. Click Finish Sketch.


<img width="378" height="470" alt="image" src="https://github.com/user-attachments/assets/e74b5a3d-226f-4d60-b450-b1eedfe1a973" />

8. Activate Extrude, choose the two rectangles, and set Operation to 
Cut with a 4 mm depth. Click OK. The ladder slats will be inserted 
into these slots.
 
9. Component 3 (Right side – Back Post and Rear Leg): Select the Right 
Plane and click Create Sketch. Repeat the same steps as for the left 
side, using identical dimensions and R2 and R3 fillets. Using New 
Component, extrude the profile by 6 mm.

10. Repeat the slot-making process to cut two 4 mm × 4 mm slots on 
the inner face.

11. Component 4: Select the Front Plane and click Create Sketch. Draw a 
35 mm × 4 mm rectangle, then click Finish Sketch.

12. Activate Extrude and input 4 mm as the value. Select New 
Component and click OK.
 
13. In the Browser panel, select the slat component, then press Ctrl + C 
and Ctrl + V to create the second slat. Position it correctly using the 
Move command.

14. Component 5 (Front Legs): Select the Front Plane and click Create 
Sketch. Using the dimensions from the drawing, draw a 6 mm × 40 
mm rectangle. Click Finish Sketch.
 
15. Activate Extrude and input 6 mm as the value. Select New 
Component and click OK.
 
16. Select the front leg component, then press Ctrl + C and Ctrl + V to 
create the second front leg.
 
17. Assembly: Open the Assemble menu and select Joint. Pick the two 
faces to be connected, for example the end face of a slat and the 
slot face on the back post. Set Joint Type to Rigid and click OK.


<img width="312" height="458" alt="image" src="https://github.com/user-attachments/assets/1251fa17-fba2-48ce-a9e2-94dee933989a" />

18. Repeat the same process to connect the seat, rear legs, front legs, 
and the two slats. Make sure every component is fixed correctly and 
stays in place.


19. Final Drawing: Once the assembly is finished, switch to the Drawing 
workspace and prepare the drawing in ISO standard format. Insert 
the front, side, and isometric views along with their dimensions. 
Review all the views, then save the final drawing.


<img width="315" height="415" alt="image" src="https://github.com/user-attachments/assets/77a0ca9c-7ae8-4c09-a31e-8f43a6d42442" />



## INPUT: 
![image](https://user-images.githubusercontent.com/113594316/199641859-1ebade5e-7bb4-4047-aa4b-89ae1d934ba0.png)

## OUTPUT:


<img width="657" height="586" alt="image" src="https://github.com/user-attachments/assets/94949a0e-033f-4e2d-a137-b7ee1234aa10" />


<img width="705" height="490" alt="image" src="https://github.com/user-attachments/assets/e02a0285-a8e7-4f3e-81e2-72e86feff0da" />



## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
