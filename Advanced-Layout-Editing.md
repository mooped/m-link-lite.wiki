# Advanced Layout Editing

M-Link lets you customise your Drive Screen layout to tailor your controls to your robot design.

![M-Link Layout Editor Screen Flipper Preset Loaded](images/m-link-layout.png)

The layout editor has 3 panels. On a desktop browser they will be arranged as shown. On a mobile browser they will be stacked vertically. Layout editing is doable on a phone, but using a laptop or desktop computer is much easier if you are making complex changes.

The top left panel is a miniature version of the Drive screen. This can be used to test out the changes you are making while editing.

The right hand panel (or middle panel on mobile) is where the controls on your drive screen are defined.

The bottom left panel is a mixing matrix and its main use for most users is to reverse or scale individual channels. Find the 1 in the row or column of the channel you want to reverse and change it to -1 to reverse that channel. Enter a smaller number e.g. 0.5 or -0.25 to scale the output down. If there are multiple non-zero numbers in a row that output will be a mix of values taken from multiple controls on your drive screen.

After making edits, remember to hit the **Save** button next to the presets dropdown to avoid losing your changes.

## Grid Layout

The Drive Screen is a 5x5 grid of controls (implemented using CSS grid).

The Drive Screen supports up to six panels, but by default only Panel 1 is used and it is a Dynamic Joystick that fills the screen.

![M-Link Panel 1 Settings](./images/m-link-panel.png)

Each panel supports the same set of settings.

### Panel Layout Settings

The following settings are present for each panel and define its layout on the drive screen:

- **Width** - Sets the width (1-5) of the panel
- **Height** - Sets the height (1-5) of the panel
- **Foreground** - Foreground colour of the panel
- **Background** - Background colour of the panel

By making Panel 1 smaller and configuring other panels you can define extra controls.

You can manipulate the order and use **Padding** controls to fill gaps to create arbitrary layouts. It's best to play around or look at the presets to get a feel for how this works. The layout uses CSS Grid with [grid-auto-flow: row dense](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-auto-flow) so panels are packed as tightly as possible from left to right, top to bottom.

### Control Settings

The following settings are present for each panel and define the control within that panel:

- **Type** - Defines the type of control in this panel - these are described later
- **X/B Channel** - Defines which channel the X axis of a joystick or a button drives
- **Y Channel** - Defines which channel the Y axis of a joystick drives
- **Idle Value** - Defines the minimum value a joystick will output or the value a button will output when not pressed
- **Active Value** - Defines the maximum value a joystick will output or the value a button will output while pressed
- **Label** - Defines the label that will be displayed on padding or button controls

### Control Types

The panel Type setting allows choosing various types of control.

![M-Link Control Types](./images/m-link-controls.png)

- **Unused** - This panel is not used and takes up zero space in the grid/has no effect on the layout
- **Dynamic Joystick** - A joystick that appears when the panel is pressed and outputs a value based on how far it is dragged from the initial location - useful for precise controls
- **Static Joystick** - A joystick that is fixed in the centre of the panel and always visible - useful for entering large inputs rapidly but harder to make small precise movements
- **X Stick** - A Static Joystick that is limited to the X (horizontal) axis
- **Y Stick** A Static Joystick that is limited to the Y (vertical) axis
- **X Slider** - Like an X Stick, but retains its last value when released instead of returning to centre - useful for grabbers
- **Y Sider** - Like a Y Stick, but retains its last value when released instead of returning to centre - useful for grabbers
- **Button** - The panel becomes a pressable button that outputs its Idle Value unless pressed in which case it outputs its Active Value - useful for triggering flippers or other cases where you need to toggle between two fixed values - supports the Label field to make it clear what the button does
- **Padding** - This panel contains no functional controls but can be used to fill space in the grid to achieve your desired layout - supports the Label field to allow adding text to your layout.

## Mixing

Mixing is implemented with the matrix at the bottom left of the Layout Editor (bottom on mobile).

Each panel defines the channels its control will output to. Values from controls set to use channels 1 through 6 are added up and routed to the matrix. Controls can write to channel 0 to throw away the value (useful if you are using all the channels to avoid unintended side effects).

The values from the controls form an 6x1 input vector to the matrix which is multiplied by the 6x6 matrix to produce a vector of outputs that control the servo/ESC outputs on the M-Link Lite board.

The column of numbers to the right of the matrix provides a real time preview of the value being output (scaled from -1 to 1) to help understand or debug your mixing matrix.

Each output is the sum of the values in the corresponding row of the matrix multiplied by the input corresponding to that row.

In the default diagonal matrix each channel is routed to the same numbered output with the value in the cell allowing easy inversion or scaling of the outputs.

Simple mixing for tank steering can be implemented as in the Mixer preset:

![M-Link Mixer Setup for Tank Steering](./images/m-link-mixer.png)

Output 1 is (1 x Input 1) + (1 x Input 2)
Output 2 is (-1 x Input 1) + (1 x Input 2)

A positive value on Input 1 (the X axis of the joystick by default) drives Output 1 (motor 1) forwards and Output 2 (motor 2) backwards resulting in the robot turning.
A positive value on nput 2 (the Y axis of the joystick by default) drives Output 1 (motor 1) and Output 2 (motor 2) both forwards resulting in the robot moving forwards.

The rest of the matrix maps Inputs 3 through 6 to Outputs 3 through 6 as normal.

By picking appropriate values for the matrix you can implement more complex setups like holonomic drive or omni drive.