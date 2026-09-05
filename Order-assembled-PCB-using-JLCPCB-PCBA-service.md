---
Ordering PCBA from JLCPCB
If the repository release includes:
A Gerber ZIP file
A BOM file
A CPL file
you can order the board with assembly from JLCPCB.
PCBA means JLCPCB will manufacture the PCB and solder the supported components onto it.
---
Step 1: Open JLCPCB
Go to: https://jlcpcb.com
Create an account or log in.
---
Step 2: Upload Gerber File
Click Quote Now
Upload the Gerber ZIP file
JLCPCB will automatically detect:
Board size
Layer count
Drill data
---
Step 3: PCB Settings
Use the same recommended options as the standard JLCPCB PCB order:
Layers: 2
Thickness: PS2 Hat 1.6 mm / PS1 Adapter 1 mm / PS2 PiZero2W Hat 1.2 mm
Material: FR-4
Copper Weight: 1 oz
Surface Finish: HASL (Lead-Free)
Solder Mask: Any
Silkscreen: White
Leave advanced settings unchanged.
---
Step 4: Enable PCB Assembly
Set PCB Assembly to Yes
Select Top Side unless the files for the project state otherwise
Leave the remaining assembly options at their defaults
---
Step 5: Upload BOM and CPL Files
JLCPCB will request two additional files:
Upload the supplied BOM file
Upload the supplied CPL file
The BOM lists the required components.
The CPL tells JLCPCB where the components should be placed.
JLCPCB will automatically:
Match components
Display component availability
Generate an assembly preview
---
Step 6: Review Components
Check that:
All required components are matched
Component values are correct
Package sizes are correct
Any suggested alternatives are suitable
If a component is missing or unavailable, review it before continuing.
---
Step 7: Preview the Assembly
Use the assembly preview to verify:
Component positions
IC orientation
Connector orientation
Diode and LED polarity
If something looks wrong, do not continue. Check that the BOM and CPL files match the Gerber revision.
---
Step 8: Checkout
Choose the PCB quantity
Choose the assembly quantity
Add to cart
Select shipping
Pay
JLCPCB will manufacture the PCB and assemble the supported components before shipping.
---
PCBA Notes
Always use the Gerber, BOM, and CPL files from the same project revision.
Component availability can change.
Review any substitute components before accepting them.
Some through-hole components may require manual soldering.
If BOM and CPL files are not included for a project, order it as a standard PCB only.
---
Common PCBA Mistakes to Avoid
❌ Uploading a BOM or CPL from a different board revision  
❌ Skipping the assembly preview  
❌ Ignoring missing or unavailable components  
❌ Accepting substitute components without checking them  
❌ Choosing the wrong PCB or assembly quantity  
❌ Assuming all through-hole components will be assembled
---
Replace the final line of the existing guide:
```text
This guide covers PCB fabrication only.
```
with:
```text
This guide covers both PCB fabrication and JLCPCB PCB Assembly (PCBA) where assembly files are provided.
```