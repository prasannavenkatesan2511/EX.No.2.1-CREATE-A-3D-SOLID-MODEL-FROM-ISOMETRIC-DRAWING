# EX.No.2.1  CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date:12\10\26

## AIM
To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE


**STEP-1: Start the sketch command**
Open a new design workspace in Autodesk Fusion 360. On the top toolbar under the Solid tab, navigate to the Create panel and select Sketch > Create Sketch (or press the shortcut key S and search for Create Sketch) to enter the 2D sketching environment.

**STEP-2: Select the Sketch Plane**
Once the three standard reference planes appear at the center of the workspace, move your cursor over and click on the Front (XZ) Plane (the vertical plane facing toward you) to set it as your active drawing surface.

**STEP-3: Create a Rectangle**
1. In the Sketch toolbar, select Sketch > Rectangle > Center Rectangle so the rectangle expands evenly from a central point.
2. Move your cursor over the origin (center point (0,0)) of the sketch grid until you see a blue snap indicator box appear, confirming the cursor is locked to the center.
3. Click once on the origin to set the center point and drag the mouse outward to start forming the rectangle.
4. Type 100 mm for the width, press the Tab key on your keyboard to switch to the height input box, and enter 60 mm for the height.
5. Click once more (or press Enter) to place and lock the dimensioned rectangle onto the plane.
6. Click Finish Sketch on the top right of the toolbar to exit the 2D sketch mode and return to the 3D modeling workspace.

**STEP-4: Extrude Rectangle in XZ Plane**
1. On the top toolbar under the Create panel, select Extrude (or press the shortcut key E).
2. Click inside the closed profile of the Rectangle sketch you just created so it highlights in blue.
3. Drag the directional arrow or click the distance input field to set the extrusion direction.
4. Type in the value of 30 mm to give the rectangular profile its 3D depth/thickness.
5. Press ENTER to accept the value and generate your base rectangular solid block.

**STEP-5: Start the sketch command**
To add the next feature onto your existing 3D block, go back to the top toolbar and select Sketch > Create Sketch to start a new 2D sketch.

**STEP-6: Select the Sketch Plane**
Instead of choosing an origin plane, move your cursor over your 3D rectangular block and click directly on the FRONT SURFACE of the rectangular block (the 100 mm × 60 mm flat face) to sketch directly onto that surface.

**STEP-7: Create a CIRCLE**
1. From the Sketch toolbar, select Sketch > CIRCLE > CENTER CIRCLE (or press the shortcut key C).
2. Hover your cursor over the origin (center) of the sketch face until the cursor snaps directly to the center point.
3. Click once on the center point to anchor the circle and drag outward.
4. Press the Tab button if needed to highlight the diameter input box, and enter the value DIA 100 mm (100).
5. Click again to place and lock the circle onto the front face.
6. Click Finish Sketch in the toolbar after completing the circle to return to 3D mode.

**STEP-8: Extrude CIRCLE**
1. Select the Extrude command (E) from the Create panel.
2. Select the closed circular sketch profile (note: ensure you select the circular profile regions overlapping the rectangle sketch so the full circle extrudes cleanly).
3. Click the distance input field or arrow handle to prepare for entering the depth.
4. Type in the value of 20 mm (and ensure the Operation in the dialog box is set to Join so it merges with the rectangular block).
5. Press ENTER to accept the value and complete the cylindrical extrusion.

**STEP-9: Start the sketch command**
To create the final upper feature of the isometric model, select Sketch > Create Sketch from the top toolbar once again.

**STEP-10: Select the Sketch Plane**
Orbit or view the model from above, then click directly on the TOP SURFACE OF RECTANGLE (the horizontal top face of the 100 mm × 30 mm rectangular base) to set it as your active sketch plane.

**STEP-11: Create a line**
1. Select Line command: From the Sketch toolbar, click the Line command (or press the shortcut key L).
2. Draw the projections in the diagram: Click point-by-point along the top surface to draw the required lines and geometric projections shown in your reference isometric drawing, applying exact dimensions and making sure the lines form a closed loop/profile.
3. Click Finish Sketch: Once all lines are properly constrained and closed, click Finish Sketch on the toolbar to exit the sketch environment.
4. Extrude the sketch: Select the Extrude (E) tool, click the newly sketched closed profile on the top surface, enter the required extrusion height/depth from your drawing (choosing Join to add material or Cut to remove material as shown in the isometric view), and press ENTER to finish the 3D solid model.

### SKETCH
<img width="802" height="562" alt="ex 2 1 drawing" src="https://github.com/user-attachments/assets/62ed28da-1c94-4366-9d5f-559da7b65ee3" />


### OUTPUT
<img width="1260" height="762" alt="2 1 input" src="https://github.com/user-attachments/assets/6e669d9c-a4f9-46a4-8ea7-2293d7615137" />


### RESULT
Thus, the 3D model is created from given isometric drawing.
