EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING

AIM:
To create a 3D model from the given isometric drawing using fusion 360 tool.

REQUIREMENTS:
Autodesk fusion 360
Windows 10
16 GB of RAM (integrated graphics recommend 1 GB or more)
2.5 Mbps or faster download; 500 Kbps or faster upload

PROCEDURE:
 * Open Autodesk Fusion 360 and start a new design using File > New Design.
<img width="477" height="691" alt="Screenshot 2026-11-18 091325" src="https://github.com/user-attachments/assets/9ab2b3de-e598-4f50-8e85-373ed91c6b4d" />


 * Create the Base Sketch: Select Create > Create Sketch on a reference plane (XY Plane, XZ Plane, or YZ Plane), draw the base outline using Line (L), 2-Point Rectangle (R), and Center Diameter Circle (C), and lock the measurements with Sketch Dimension (D).

 * Apply Sketch Constraints: Use Horizontal/Vertical, Tangent, Coincident, Collinear, and Trim (T) tools to clean up extra lines and fully constrain the sketch.
<img width="468" height="237" alt="Screenshot 2026-11-18 091429" src="https://github.com/user-attachments/assets/72668c47-ea40-407e-b79e-83dcf7e23867" />


 * Extrude the Base Model: Click Finish Sketch and select Create > Extrude (E) with Operation: New Body to extrude the base profile to the required depth or height.
<img width="487" height="630" alt="Screenshot 2026-11-18 091554" src="https://github.com/user-attachments/assets/37e22e3b-b6c1-4c10-8a44-4db7435a09f5" />


 * Create Bosses, Protrusions & Cutouts: Select the required face using Create Sketch, sketch additional features using Center Diameter Circle (C), 2-Point Rectangle (R), Center Rectangle, or Slot, and apply Create > Extrude (E) with Operation: Join to add material or Operation: Cut to remove material (Create > Hole for holes).

 * Add Engineering & Finishing Features: Use Create > Rib for support ribs, Modify > Chamfer for angled edges, Modify > Fillet (F) for rounded corners, and Create > Rectangular Pattern or Create > Circular Pattern if repeating features exist.


 * Inspect and Save: Verify dimensions and geometry using Inspect > Measure and Inspect > Section Analysis, then save the file using Save (Ctrl + S).

OUTPUT:
<img width="827" height="717" alt="Screenshot 2026-11-22 113545" src="https://github.com/user-attachments/assets/bb260c8e-66cd-4579-8e37-2d3d445a6caa" />


RESULT:
<img width="1022" height="717" alt="Screenshot 2026-11-22 114128" src="https://github.com/user-attachments/assets/a0290165-b830-4451-b62d-fa71ab016fe0" />

Thus, the 3D model is created from given isometric drawing.

