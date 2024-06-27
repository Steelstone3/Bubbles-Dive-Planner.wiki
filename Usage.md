# Disclaimer

I nor any contributors to the Bubbles Dive Planner Project can guarantee safety whilst using the Bubbles Dive Planner Application for diving activities. Please consult your own Scuba Diving training when planning Scuba Diving activities.

# Versions

## Main

The current in development version. Each Version-X.Y aims to be a stable increment of implementation.

## Legacy

An old stable version missing some key load/ save features.

## Iced

A MVP version written in Iced waiting on Lib-Cosmic to mature to create a better looking version in the future.

# Dive Planning

## Dive Model Selection

Select a dive model from the drop down

- ZHL16-B Model
- USN Revision 6 Model

ZHL16-B is a 16 compartment model that uses the neo-Haldane decompression model. It is used in some dive computers either in its original or an adapted form be it for more conservative profiles or a different tissue half time.

> ZH-L 16 or ZH-L 16 A (air, nitrox): The experimental set of parameters published in 1986.
>
> ZH-L 16 B (air, nitrox): The set of parameters modified for printed dive table production, using slightly more conservative “a” values for tissue compartments #6, 7, 8 and 13.

USN Revision 6 is a 9 compartment model and one of the most well researched dive models in the world. Used by the United States Navy it derives values at the point of appearance of micro bubbles in the blood stream for US service personnel. This model relies on the user being conserved with the model rather than the model having in built conservatism.

## Dive Step

A "Dive Step" is a concept for planning the dive profile

- Depth (metres)
- Time (minute)

Enter the desired depth (metres) and the time (minute) to spend at that given depth. 

### Disclaimer

Ensure that when planning a dive intended to be executed to do so within the bounds of **BOTH YOUR AND YOUR DIVE BUDDY'S** current minimum **TRAINING** and **QUALIFICATIONS**.

## Cylinder Management

### Cylinder Setup

Cylinder (tank) setup allows for the creation of cylinders (tank).

- Name
- Volume (litres)
- Pressure (BAR)
- Surface Air Consumption Rate (litres/minute)
- Gas Mixture
  - Oxygen (%)
  - Helium (%)
  - Nitrogen (%)

Enter the name, volume (litres), pressure (BAR), surface air consumption (litres/minutes) and gas mixture (%).

### Adding Cylinders

Once the cylinder is setup click the "Add Cylinder" button. This will add a cylinder to a select-able list. Click on a cylinder entered to select it.

### Gas Usage

For a cylinder that is already set up, "Gas Usage" allows for gas planning. Gas Usage displays the following information:

- Original Pressurised Cylinder Volume (l)
- Current Pressurised Cylinder Volume (l)
- Gas Remaining (l)
- Gas Used (l) (for a dive stage)

This information is displayed in read-only format when a "Dive Stage" has been calculated and updates on each subsequently calculated "Dive Stage".

## Calculate Dive Profile

Once a "Dive Plan" is setup click the button "Calculate Dive Profile". 

This will then calculate a "Dive Stage" and display both the parameters used as well as the "Dive Profile" result showing the nitrogen and helium loading.

## Result

Results appear as a list of steps in the middle of the "Dive Planner". The results are immutable and show the following information.

- Parameters used for the dive stage
- Calculated dive profile result

The parameters displayed are the following:

- Depth (metre)
- Time (minute)
- Cylinder Name
- Gas Mixture (%)
- Remaining Gas (litre)
- Used Gas (litre) (for the dive stage)

The dive profile result displays the nitrogen and helium loading of the diver in table format.

- Total Tissue Pressure (TP)
- Tolerated Ambient Pressure (TAP)
- Maximum Surface Pressure (MSP)
- Compartment Load Percentage (%) (CLP)