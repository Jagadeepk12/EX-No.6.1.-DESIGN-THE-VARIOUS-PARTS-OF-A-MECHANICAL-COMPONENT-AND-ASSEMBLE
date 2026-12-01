# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:19-11-2026
## Name:Jagadeep K
## Register No:26015584
## AIM: 
### To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
### 1. Autodesk fusion 360
### 2. Windows 10
### 3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
### 4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
### The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
### The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
### Just select a few elements and the Align tool will sort them for you.

### Derive:
### Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
### The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
### Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:

### 1. Open Autodesk Fusion, start a new design file, and set the document units to millimetres (mm).

<img width="750" height="312" alt="image" src="https://github.com/user-attachments/assets/1737d9e5-b850-4d48-8694-d25ab89ed624" />

### 2. Create a sketch on the XY plane for the base mountingplate, dimensioning the outer profile and pivot pin holes.

<img width="685" height="607" alt="image" src="https://github.com/user-attachments/assets/06e93e89-95ac-434f-b4b8-47c47ce33383" />

### 3. Extrude the base plate profile to the required thicknessand save it as a separate component.

<img width="703" height="806" alt="image" src="https://github.com/user-attachments/assets/1987c7c8-0383-4a0f-8f6d-3ade2cc5a0b4" />

### 4. Use the built-in Spur Gear generator (under Utilities >AddIns) to create two identical spur gears with matchingmodule and tooth counts.

### 5. Sketch and extrude the inner white parallel connectinglinks with accurate center-to-center hole distances.

### 6. Sketch and extrude the outer gripper arms and angled jaws to match the linkage geometry.

### 7. Apply small Fillets and Chamfers to all sharp outer edges and pin holes for smooth mechanical clearance.

### 8. Insert all individual components (base plate, two gears,two inner links, and two gripper jaws) into a main assembly file.

### 9. Apply a Rigid joint or Ground the base plate so it stays fixed in the workspace.

### 10. Use Revolute joints to attach the two spur gears to their respective pivot pins on the base plate.

<img width="697" height="545" alt="image" src="https://github.com/user-attachments/assets/d2b27223-1e88-4199-99ea-ee9f85c4afd9" />

### 11. Adjust the rotation angle of one gear slightly so its teeth mesh cleanly into the valleys of the second gear without interference.

### 12. Create a Motion Link between the two gear revolute joints with a -1 ratio so they rotate in opposite directions at equal speeds.

### 13. Connect the inner white links and outer gripper jaws to the base and gears using Revolute joints to complete the four-bar parallel linkage.

### 14. Enable Contact Sets or test the range of motion by dragging one gear to verify that the jaws open and close smoothly without colliding.

### 15. Save the completed assembly and generate a 2D engineering drawing with exploded and assembled views if required for documentation.

<img width="578" height="326" alt="image" src="https://github.com/user-attachments/assets/d791138f-564e-4212-a9e4-14de3968ef3a" />


## INPUT: 

#### LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413513-8fa5b9db-0546-49d0-ad4c-230b22984d3c.png)

#### BASE PLATE  
![image](https://user-images.githubusercontent.com/113594316/199413545-3b2fd515-6e27-4d28-9da3-c9ce20cb2a42.png)

#### GEAR LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413566-05708531-fc78-44c9-ab98-4f8a9066d318.png)

#### FINGER
![image](https://user-images.githubusercontent.com/113594316/199413594-5de9578e-5800-4e69-8c76-6a5749e31805.png)

#### ASSEMBLED VIEW
![image](https://user-images.githubusercontent.com/113594316/199413636-df0a61ce-964f-490d-9a16-e5986ebbf403.png)

## OUTPUT:

<img width="932" height="555" alt="image" src="https://github.com/user-attachments/assets/42d1fbb1-aa6e-4b67-8076-54c9c54b9c3e" />

<img width="1096" height="781" alt="image" src="https://github.com/user-attachments/assets/a539af0a-9291-4948-9cb8-27c1507c5a14" />

## RESULT:
### Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
