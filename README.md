# EX. No.3.1. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE:29/11/2026

## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
## Step 1: Create the sketch of the top-view profile
Open a new design and click Create Sketch, then select the XY (top) plane. Use the Line tool (L) to draw the U-shaped outline of the top view. Type the dimensions in the boxes while drawing: 52 mm overall length and 11 mm prong width.

<img width="462" height="327" alt="WhatsApp Image 2026-11-29 at 9 53 57 PM (4)" src="https://github.com/user-attachments/assets/26239e67-8e95-4d35-a5aa-65f21880fa48" />

## Step 2: Dimension the sketch
Use Sketch Dimension (D) to define the profile: 52 mm overall length, 40 mm overall width, both prongs 11 mm wide, and slot depth 41 mm. This leaves an 18 mm wide slot and an 11 mm wall at the closed end.

<img width="462" height="342" alt="WhatsApp Image 2026-11-29 at 9 53 57 PM (3)" src="https://github.com/user-attachments/assets/82048397-aec4-4ba4-8f13-b507803ac4df" />

## Step 3: Extrude the profile
Click Finish Sketch, press E (Extrude), and select the profile. Set Direction to One Side, enter a Distance of 32 mm, set Operation to New Body, and click OK.

<img width="551" height="396" alt="WhatsApp Image 2026-11-29 at 9 53 57 PM (1)" src="https://github.com/user-attachments/assets/fb33ba78-8215-4409-888a-6eb6a1c8fa14" />

## Step 4: Add the shank
Select the flat end face of the closed end and click Create Sketch. Draw a Center Diameter Circle of Ø18 mm at the centre of the face. Click Finish Sketch, press E, and extrude 32 mm with Operation set to Join.

<img width="637" height="367" alt="WhatsApp Image 2026-11-29 at 9 53 57 PM" src="https://github.com/user-attachments/assets/e4103082-491f-4573-9d2b-923dd4f7cc3e" />


## Step 5: Cut the pin hole
Select the side face of a prong and click Create Sketch. Draw a Center Diameter Circle of Ø16 mm, positioned 16 mm from the open end and 16 mm from the bottom edge. Click Finish Sketch, press E, and extrude with Operation set to Cut and Extent set to All, so the hole passes through both prongs.

<img width="747" height="395" alt="WhatsApp Image 2026-11-29 at 9 53 46 PM (1)" src="https://github.com/user-attachments/assets/347402b0-c1f6-4579-a02d-11e1fa98ea6e" />

## Step 6: Round the open end with a fillet
Go to Modify > Fillet (F) and select the four edges at the top and bottom of the open ends of the two prongs. Enter a radius of 16 mm and click OK. The ends become rounded and concentric with the Ø16 hole.

<img width="557" height="268" alt="WhatsApp Image 2026-11-29 at 9 53 45 PM (2)" src="https://github.com/user-attachments/assets/e4a26763-cf03-4bce-9f44-22fc1f503ac7" />

## Step 7: Create the drawing sheet
After finishing the model, click Design > Drawing > From Design. Set Standard to ISO, Units to mm, and Sheet Size to A3 (landscape). Then place the views and add the dimensions.
## INPUT:

![image](https://user-images.githubusercontent.com/113594316/198551872-276f8b80-bea8-4d4a-b2e8-bfdcd1e9d3cc.png)

## OUTPUT:

<img width="1829" height="1296" alt="EXP 3 1" src="https://github.com/user-attachments/assets/6bb45e24-0ced-4553-8e75-74deeb92dd12" />

## RESULT:
Thus, 3D model is created from orthographic projection.
