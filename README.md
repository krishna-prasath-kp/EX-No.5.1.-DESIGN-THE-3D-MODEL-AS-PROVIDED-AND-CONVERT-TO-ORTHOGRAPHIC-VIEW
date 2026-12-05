# **EX. NO. 4.1: CUT SECTION OF SOLIDS**

## Register Number : 26017238
## Name : Krishna Prasath P
## Department : Information Technology 

## **AIM**

To create the solid model from the given drawing and section the solid model.

## **REQUIREMENTS**

1. Autodesk Fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload

## **PROCEDURE**

1. Open Autodesk Fusion 360 and start a new design. Select the Top view (XZ Plane), then choose **Create Sketch**.
2. Draw horizontal and vertical reference lines through the origin. On the horizontal line, mark two points 35 mm to either side of the centre for the end holes.
3. Use **Center Diameter Circle** to draw a Ø50 mm circle at the centre. At each marked point, create an outer Ø30 mm circle (R15) and an inner Ø12 mm circle. Apply the required dimensions with **Sketch Dimension**.

<img width="633" height="667" alt="image" src="https://github.com/user-attachments/assets/d96ac2bd-3194-466e-a132-166b6c8b1714" />

4. Use the Line tool to connect the two outer Ø30 mm circles to the central Ø50 mm circle with lines along the top and bottom. Add Tangent constraints where the lines meet the circles to create smooth connections.

<img width="407" height="402" alt="image" src="https://github.com/user-attachments/assets/7ec422a7-bf48-43c2-b880-c78943d5fd66" />


5. Trim away the extra circle and line segments to complete the outer profile, keeping both Ø12 mm holes open. Click **Finish Sketch** when the outline is ready.
6. Select **Extrude** and choose the base profile, leaving the two Ø12 mm holes open. Set the distance to 10 mm to form the base plate.
7. Start a sketch on the plate’s top face and select the central Ø50 mm circular profile. Finish the sketch, then extrude it 18 mm with the **Join** operation to create the cylinder, bringing the total height to 28 mm.
8. Create a sketch on the cylinder’s top face and draw a centred Ø20 mm circle using **Center Diameter Circle**. Finish the sketch, then use **Extrude** with **Cut** and **Through All** to make the centre hole.
9. Start a sketch on the top face and draw a centred Ø30 mm circle. Finish the sketch, then use **Extrude** with the **Cut** operation. Set the depth to 6 mm to create the counterbore.

<img width="383" height="495" alt="image" src="https://github.com/user-attachments/assets/cca10dfe-29d3-448f-90aa-4332437a19d8" />


10. On the Front view (XY Plane), start a sketch and draw a Ø6 mm circle on the vertical centreline, 12 mm below the cylinder’s top. Finish the sketch.
11. Use **Extrude** with **Cut** to extend the side hole inward until it connects with the centre hole.
12. Review the dimensions: Ø50 mm, Ø30 mm counterbore with 6 mm depth, Ø20 mm centre hole, two Ø12 mm holes, Ø6 mm side hole, R15 mm, 70 mm between the end holes, 10 mm base thickness, and 28 mm overall height. Save the completed model using the required file name.
13. Open the Drawing workspace and create a drawing using the ISO standard. Add Top, Front, Right Side, and Isometric views. Include a section view of the Front view to show the internal holes, add the required dimensions, review the drawing, and save it.

## **INPUT**

<img width="722" height="417" alt="image" src="https://github.com/user-attachments/assets/e12fb507-e9b0-464c-b982-a41cf3ee24a8" />


## **OUTPUT**

<img width="686" height="460" alt="image" src="https://github.com/user-attachments/assets/4dbe579d-ec75-4075-a781-441639308d12" />
<img width="710" height="517" alt="image" src="https://github.com/user-attachments/assets/818c430e-a473-4859-ba5c-4b73a198be35" />

## **RESULT**

Thus, the cut section for the solid model is created.
