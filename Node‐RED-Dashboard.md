# Introduction to Node-RED Dashboard

Node-RED Dashboard is a set of nodes that allows users to create a web-based user interface for monitoring and controlling data flows in Node-RED. It provides various UI components such as buttons, charts, gauges etc, to visualize and interact with data in real time. As we move forward with documentation we will explore various `ui_nodes` and their usage. 

## Accessing Node-RED Dashboard

To access Node-RED Dashboard, open [http://localhost:1880/ui](http://localhost:1880/ui) in your browser.

## Installation of Node-RED
To install Node-RED using Docker, please refer to the [Readme](https://github.com/bungernut/lab_iotstack/blob/main/README.md). 


## Installation of Node-RED dashboard
* Install the node-red-dashboard package
* Click on the top-right menu "Manage palette".
* Go to the Install tab.
* Search for node-red-dashboard you want to use and click Install
* On the left find dashboard nodes
* Drag and drop a node you want o work with on the flow editor.
* Double-click on the node to configure it
* Assign the node to a dashboard group and tab
* Click Deploy to save your node


# Dashboard types

## Control & Interaction Widgets

* `ui_button`: A clickable button that can trigger flows or actions when pressed and be customized by color, background and etc.
* `ui_switch`: supports on/off values different icons and colors change based on the state.
* `ui_slider`: A horizontal slider that supports within custom min/max ranges and step size.



## Display & Visualization Widgets

* `ui_text`: a read-only widget for displaying static or dynamic text values.
* `ui_text_input`: provides user with an input field that supports text, password, email, number, telephone input and color, time, daytime, week, month picker.
* `ui_gauge`: displays numeric value in four types: gauge, donut, compass, and level. Has custom color and value ranges.
* `ui_chart`: visualizes numeric data as time series or categories. Supports line, bar, and pie, polar, radar charts. Supports multiple data series, color customization.


# Passing dynamic data

* Each dashboard node passes incoming messages and updates based on the msg.payload value.
* msg.payload is used for real-time data updates, so widgets update dynamically when receiving new messages.
- Types of properties that can be passed are:
  - Boolean (true/false values) for switches and toggles
  - Number (numeric values) for gauges, sliders, charts
  - String (text values) for text nodes 
  - Array (lists of values) for charts
  - Object (key-value structured data) for charts



# Customization

* Changing themes and layouts in the Dashboard settings

* Adjusting sizes, colors, values and grouping of UI elements


## Example of Dashboard Usage: Displaying LabJack Temperature Sensor Data

* Install gauge ui node and connect it to the temperature function node

* Install debug node and connect it to the temperature function node

* Customize values, groups, units, range and colors of gauge node

* Deploy all changes

* Activate debug node and start reading debug messages

* Go to http://localhost:1880/ui and check if values displayed on the gauge are the same as the ones you are getting from the debug node for temperature sensor

* Monitor how values dynamically change on dashboard at the same time as they change in msg.payload

## Tabs and groups
* On the right sidebar of node-red, click on the a dropdown and select Dashboard

<img width="313" alt="Screenshot 2025-04-17 at 09 45 47" src="https://github.com/user-attachments/assets/42eebc92-a0e1-4448-a689-c3e8889685ad" />

* Than go to layout and under Tabs & Links click + button to create a new tab and under the tab add new group(s)
* Tabs are similar to the pages, and groups organize your vizualization 
* Once created, assign your UI nodes to the appropriate group in each node’s config.


## Sizing in dashboard
* You can adjust the sizing of your group as well as widget sizes since dashboard is grid-based
* to adjust widget click on the ui_visualization you want to adjust and click on "size" there you can select width and height

<img width="416" alt="Screenshot 2025-04-17 at 09 58 37" src="https://github.com/user-attachments/assets/96014716-59f6-47d9-a147-854be05f226a" />

* to resize group you can go to dashboard->layout->select and start editing the group you want to resize and change the width

<img width="416" alt="Screenshot 2025-04-17 at 10 02 03" src="https://github.com/user-attachments/assets/2c8ce511-e03c-44d5-ab6e-6022d1280c01" />

* if you will select size 6x1 for widgets and 12x1 for your group you will get a cleaner and more balanced layout


## `Inject` (Timestamp Node)

The inject node, also referred to as the timestamp node, is used to trigger a flow either manually or at a set interval.

### Key Configuration Options:

* Payload: This sets the data type and value that will be passed (e.g., timestamp, string, number, etc.)
* Topic: Optional string for identifying the purpose of the payload
* Repeat:
  - None: Manual injection only
  - Interval: Set to repeat every X seconds, minutes, or hours 
  - Time of day: Triggers once daily at the specified time

* Start/Stop:
  - Specify a time range when the node is allowed to inject

* Name: Optional label to make the node recognizable in your flow


## `ui_chart`
It allows you to visualize real-time data in various chart forms that we will discuss below.
1. Add a chart node by dragging ui_chart node into your flow
2. Double click the to set up
* Group: Assigns the chart to a dashboard group
* Label: This is the title shown above the chart on the dashboard
* Chart type: to select how your data will be visualized. 
Options are -  
  - line 
  - bar (vertical)
  - horizontal bar 
  - pie 
  - polar area 
  - radar 
  - Legend: Shows labels for each data series
  - X-axis: Controls how much data over time to display or display a fixed number of points
  - Y-axis: Defines the value range shown vertically. Minimum expected value and maximum expected value
  - X-axis Label: Format for displaying timestamps along the X-axis.
  - as UTC: toggle to display in Coordinated Universal Time instead of local time.
  - Series Colours: You can assign different colors to differentiate multiple inputs.
  - Interpolate (for linear graph)

Controls how the lines are drawn between points:
  - linear: Straight lines between points
  - step: Creates step-wise plots
  - bezier, cubic, cubic-mono: Smooth curves 

## One of the possible sways to set up a basic `ui_chart` is to:
* drag an "inject" node to your flow
* drag the "function" node
* drag the "ui_chart" node 
* connect all nodes: inject->function->ui_chart
* code the function and set up the ui_chart and don't forget to deploy the flow
* look at your results at dashboard 

## Example of all `ui_chart` visualizations
<img width="681" alt="Screenshot 2025-04-17 at 09 32 38" src="https://github.com/user-attachments/assets/2ef8c197-d10f-4e97-b34d-f6b4cfceb12b" />


## `ui_gauge`
Is used to display single numerical values in a circular format—ideal for real-time sensor readings like temperature, humidity, pressure, etc.

## Display Configuration
* Group: Assigns the chart to a dashboard group
* Type: Defines the style of the gauge.

Options are:

 - Gauge (default circular dial)

 - Donut (semi-circle gauge)

 - Level (horizontal fill bar) (!Note!: "Level" only works correctly if the Value Format remains as {{value}}. However, you can still modify the Units field.)

 - Compass (directional needle)

* Label: This is the text shown above the gauge
* Value format: Controls how the value is shown inside the gauge.
Syntax: {{value}}:

 - {{value | number:1}} → 1 decimal place

 - {{value | number:3}}°C → 3 decimals with °C

 - {{value}}% → adds a percent sign

* Units: Optional sub-label (shown under the value)
* Range: Set the minimum and maximum values that the gauge will accept and display
* Color Gradient: Defines how the gauge color changes across the value range
* Fill Gauge from Centre: If checked, fills from the center outwards instead of clockwise.

### One of the possible sways to set up a basic `ui_gauge` is to:
* Drag an "inject" , "function" and "ui_gauge" nodes into the flow
* connect all nodes: inject->function->ui_chart
* code the function and set up the ui_gauge and don't forget to deploy the flow
* go to the dashboard


## Example of all `ui_gauge` visualizations
<img width="648" alt="Screenshot 2025-04-17 at 10 36 03" src="https://github.com/user-attachments/assets/e4ca1a3b-08e6-40a9-b3e7-78bae4ac32bf" />

## `ui_text` and `ui_text_input`
ui_text_input allows users to input values manually into the dashboard. You can process those values for logic, control, or display purposes.

## Display Configuration

* Group: Select the UI group where the widget will appear.

* Size: Auto or custom

* Label: Text label displayed above or next to the input field
* Tooltip: Text label displayed above or next to the input field
* Mode: Data type for input: text, number, email, password, etc
* Delay: Time delay before output is sent after typing
* if msg arrives: Determines if external msg.payload overrides the input value


## `ui_text` is read-only and is used to show dynamic values (like temperature, sensor status, etc.) in a formatted way. Not editable for the viewer. 

# Simple setup

* drag an "ui_text_input" node to your flow
* drag the "ui_text" node
* connect all nodes: ui_text_input->ui_text
* set up both nodes
* go to the dashboard and test it out


## Example of `ui_text` and `ui_text_input`
<img width="649" alt="Screenshot 2025-04-17 at 10 59 58" src="https://github.com/user-attachments/assets/fd8dea6f-8c0d-4142-a26a-7978e21b220c" />


## `ui_slider`

The `ui_slider` allows users to select a value within a defined range by dragging a handle across a horizontal bar. It's useful for inputting numeric values like setting temperature thresholds, brightness, volume, or controlling levels in IoT systems.

## Configuration Fields:

* Tooltip: Optional hover text

* Range: Min and max value and step increment

* Output: Defines how often output is sent 

* Payload: By default sends the current numeric value

* Topic: Optional string

* Name: Internal label used for node reference

## Sample flow
* drag an "ui_slider" node to your flow
* drag the "ui_text" node
* connect all nodes: ui_slider->ui_text
* set up both nodes
* go to the dashboard and try drugging the slider 

## Example of using `ui_slider`
<img width="361" alt="Screenshot 2025-04-17 at 11 06 35" src="https://github.com/user-attachments/assets/8bf9d22c-dffe-440f-9849-32d5e5f4a7c9" />


## `ui_switch`
The `ui_switch` node provides a toggle switch that lets users turn something on or off. It’s perfect for controlling things like lights, pumps, fans, alarms, and triggering logic in your flows.

# Configuration Options 
* Group: Select the dashboard group this switch belongs to.

* Size: Controls the width and height of the switch 

* Label: Text shown next to the switch, such as "Power", "Status" etc

* On Payload: the value sent in msg.payload when the switch is turned ON.
Example: true, 1, "ON", etc.

* Off Payload: The value sent in msg.payload when the switch is turned OFF.
Example: false, 0, "OFF", etc.

* On Label: Custom label inside the switch when it’s toggled ON.
Example: ON, Enabled

* Off Label: Label shown when switch is toggled OFF.
Example: OFF, Disabled

* Colour When On: Lets you choose a color for the ON state.

* Colour When Off: Lets you choose a color for the OFF state.

* Pass-through: When checked, allows incoming messages to pass through the switch output without blocking them.


## sample flow
* drag an "ui_switch" node to your flow
* drag the "ui_text" node
* connect all nodes: ui_switch->ui_text
* set up both nodes
* go to the dashboard and try toggling it on and off 

## Example of using `ui_switch`
<img width="317" alt="Screenshot 2025-04-17 at 11 09 35" src="https://github.com/user-attachments/assets/75f2bece-8d42-48c2-9041-44df210d45e2" />

## `ui_button`
The `ui_button` node allows you to trigger flows through a user interface button press. It’s often used for actions like refreshing data, clearing charts, or starting processes.

# Configuration Fields:

- Icon: (Optional) You can add Material Design or Font Awesome icons (e.g., fa-refresh, fa-play)

- Color: Change text color 

- Background: Change background color (green for "Refresh", red for "Clear").

- Payload: The value that will be sent when the button is pressed (e.g., [] to clear chart, or 1 to trigger logic)

- Topic: Optional tag to identify the button’s action

Name: An internal name to help identify the node in your flow.
## Example of using `ui_button`
<img width="586" alt="Screenshot 2025-04-23 at 01 08 37" src="https://github.com/user-attachments/assets/8960b7a6-bbdb-459a-aad0-3e6a35e143c7" />


## `ui_template`
The `ui_template` node allows you to insert custom HTML and CSS into your Node-RED dashboard. Which makes it the most customizable and flexible nodes since you can create with it custom layouts, format your own widgets, embed your own images, charts etc.

## Simple setup

* drag an "ui_template" node to your flow
* adjust the configuration and past your code into a template section
* assign it to a dashboard group and adjust the size.
* deploy your changes go to the dashboard and test it out

## Display Configuration
- Group: assign the widget to a specific dashboard group 

- Name: changes label of node to help organize your flows (optional)

- Size: Choose width/height units for the space your `ui_template` will take

- Template: Paste your custom HTML code

## General Customization Options

- HTML (for structure) and content of the widget

- CSS (for styling elements such as position, color, font etc.)

## Example: Overlaying Sensor Data on a P&ID Diagram
The `ui_template` was used to display a P&ID diagram with sensor values that update dynamically and overlayed on top of it.

## Image Setup

To paste image of the P&ID diagram into the dashboard the format from png was changed to a base64 encoded string and an <img> tag was used in HTML code. Base64 is a way to encode binary data (such as images) into a text format that can be embedded directly in HTML. Follow instructions below to convert your png into a base64 string on MAC.
* Open terminal
* paste command: base64 -i "you_image_file_name" -o encoded.txt
* if you want to make sure that file was created paste command: ls encoded.txt
* open encoded.txt and copy the string from encoded.txt to the ui_template code, so it will look like this

```
<img src="data:image/png;base64, YOUR_BASE64_STRING_HERE" style="width: 100%; height: 100%;">
```

# `ui_template` Code Breakdown 

## Code snippet for two of the sensors 
This code displays an image of the P&ID diagram with 2 sensor values PT1 and MFC displayed on top of the image.

```
<div style="position: absolute; top: 274px; left: 282px; font-size: 10px; font-weight: bold; background-color: white; border: 1px solid black; font-family: monospace; padding: 2px"> 
<span style="color: red;">PT1:</span>
<span style="color: black;">{{msg.payload.PT1}} Bar</span> 
</div>

<div style="position: absolute; top: 261px; left: 615px; font-size: 10px; font-weight: bold; background-color: white; border: 1px solid black; font-family: monospace; padding: 2px"> 
<span style="color: blue;">MFC:</span> 
<span style="color: black;">{{msg.payload.MFC}} slm</span> 
</div> 
```

## HTML and CSS structure explanation
- `<div>` defines a section or container
- `<div style="..">` is the CSS property that sets up layout
   - width: 100%; height: 100%; → fills all dashboard space
   - overflow: hidden; → cuts off content outside of the container (prevents scrollbars)
- `<img>` embeds the base64 image
- `position: absolute` allows to place the element in the specific position
  - `top` and `left` in pixels used to position the element in the top left corner
  -  `color: x;` sets the text color. Replace x with a valid CSS color value
- `{{msg.payload.name_of_the_sensor}}` a binding that inserts the real-time data
- `<span>` used to style parts of a line differently. In the code example MFC was in blue color and value of MFC was in black
- `font-family: monospace` makes spacing consistent across characters
- `font-size: 10px;` sets the size of the text
- `font-weight: bold;` which turns the text bold
- `background-color: white;` sets background color to white for better readability 
- `border: 1px solid black;` adds a thin black border around the text box
- `padding: 2px;` ads space between the border and text itself


## Custom color based on value of the sensor
```
<span style="color: {{msg.payload['Pneumatic Valve'] === 'OPEN' ? 'red' : 'green'}};">
{{msg.payload["Pneumatic Valve"]}}
</span>
```
* Dynamically changes text color in that case to red when (valve) is open and to green when (valve) closed. We don't want valve to be open; hence, green indicates normal state of valve.
* This setup works using conditional logic

## How to display sensor data dynamically on the P&ID diagram

To dynamically display live sensor values on top of the P&ID diagram you will need to combine bindings `{{msg.payload.name_of_the_sensor}}`, function nodes with msg.topic set per sensor, and a join node to combine data from multiple sensors.

**Use Template Binding**

`PT1: {{msg.payload.PT1}} Bar` will automatically update the dashboard when a new msg.payload containing PT1 is received. Where Bar is a sensor unit.

**Function Node configuration**

Each sensor’s function node should output:

- The value as `msg.payload`
- The label as `msg.topic`

_For example:_
`msg.topic = "PT1";`    // where "PT1" is sensor's name used in the HTML. Names are case-sensitive and every `msg.topic` must match the name used in template.

**What's a join node**

`join` node can collects multiple messages while using `msg.topic` as key outputting a combined `msg.payload` object. 

### How to set up `join` node:

- Drag a join node into your flow

- Set it to Manual mode

- Combine each msg.payload into a key/value object

- Use msg.topic as the key

- Set the count to the number of sensors (in our case 5)

- Enable "and every subsequent message" to allow continuous updates

## Final setup summary

- Drag your `ui_template` node into the flow

- Insert your base64 PNG using <img> element

- Paste your custom HTML code into the template

- Create function nodes for each sensor and set:

   - msg.payload = sensor value

   - msg.topic = "name_of_the_sensor"

- Use a join node to combine all sensor values 

- Connect all nodes: all `function` nodes from your sensors → `join` node → `ui_template` node

- Deploy and look over at dashboard to adjust the location of sensor values on the P&ID diagram image


## Tips for organizing and customizing

* Group sensors from say groups color, such as 'PT' sensors red

* Keep font-size and borders consistent and make them visible

* Use padding and background-color (in my case white) to improve text visibility and readability

* Adjust images size and lay out sensors next to the diagrams but make sure to improve readability, not lower it

* Play around with different sensor's designs and select ones that works the best in your opinion 

## Example of how this `ui_template` will look like
<img width="1182" height="703" alt="Screenshot 2025-09-05 at 02 06 34" src="https://github.com/user-attachments/assets/4969dea7-5c9c-403e-adcd-32eb57f007b7" />

### Full final code for the P&ID diagram that was used in `ui_template`

```html
<div style="width: 100%; height: 100%; overflow: hidden; position: relative;">
  <img src="data:image/png;base64, name_of_the_64base_string "
style="width: 100%; height: 100%;">
  <div style="position: absolute; top: 274px; left: 282px; font-size: 10px; font-weight: bold; background-color: white; border: 1px solid black; font-family: monospace; padding: 2px">
    <span style="color: red;">PT1:</span>
    <span style="color: black;">{{msg.payload.PT1}} Bar</span>
  </div>

  <div style="position: absolute; top: 240px; left: 435px; font-size: 10px; font-weight: bold; background-color: white; border: 1px solid black; font-family: monospace; padding: 2px">
    <span style="color: red;">PT2:</span>
    <span style="color: black;">{{msg.payload.PT2}} Bar</span>
  </div>
  
  <div style="position: absolute; top: 160px; left: 695px; font-size: 10px; font-weight: bold; background-color: white; border: 1px solid black; font-family: monospace; padding: 2px">
    <span style="color: red;">PT3:</span>
    <span style="color: black;">{{msg.payload.PT3}} Bar</span>
  </div>

  <div style="position: absolute; top: 31px; left: 192px; font-size: 10px; font-weight: bold; background-color: white; border: 1px solid black; font-family: monospace; padding: 2px">
    <span style="color: red;">PT4:</span>
    <span style="color: black;">{{msg.payload.PT4}} Bar</span>
  </div>

  <div style="position: absolute; top: 385px; left: 190px; font-size: 10px; font-weight: bold; background-color: white; border: 1px solid black; font-family: monospace; padding: 2px">
    <span style="color: red;">PT5:</span>
    <span style="color: black;">{{msg.payload.PT5}} Bar</span>
  </div>
  
  <div style="position: absolute; top: 261px; left: 615px; font-size: 10px; font-weight: bold; background-color: white; border: 1px solid black; font-family: monospace; padding: 2px">
    <span style="color: blue;">MFC:</span>
    <span style="color: black;">{{msg.payload.MFC}} slm</span>
  </div>

  <div style="position: absolute; top: 492px; left: 70px; font-size: 10px; font-weight: bold; background-color: white; border: 1px solid black; font-family: monospace; padding: 2px">
    <span style="color: green;">Vacuum:</span>
    <span style="color: black;">{{msg.payload.Vacuum}} mTorr</span>
  </div>
  
  <div style="position: absolute; top: 378px; left: 440px; font-size: 10px; font-weight: bold; background-color: white; border: 1px solid black; font-family: monospace; padding: 2px">
    <span style="color: navy;">MFM:</span>
    <span style="color: black;">{{msg.payload.MFM}} slm</span>
  </div>
  
  <div style="position: absolute; top: 246px; left: 46px; font-size: 10px; font-weight: bold; background-color: white; border: 1px solid black; font-family: monospace; padding: 2px">
    <span style="color: darkred;">T11:</span>
    <span style="color: black;">{{msg.payload.T11}} K</span>
  </div>
  
  <div style="position: absolute; top: 564px; left: 123px; font-size: 10px; font-weight: bold; background-color: white; border: 1px solid black; font-family: monospace; padding: 2px">
    <span style="color: darkred;">T12:</span>
    <span style="color: black;">{{msg.payload.T12}} K</span>
  </div>
  
  <div style="position: absolute; top: 588px; left: 123px; font-size: 10px; font-weight: bold; background-color: white; border: 1px solid black; font-family: monospace; padding: 2px">
    <span style="color: darkred;">T13:</span>
    <span style="color: black;">{{msg.payload.T13}} K</span>
  </div>
  
  <div style="position: absolute; top: 628px; left: 192px; font-size: 10px; font-weight: bold; background-color: white; border: 1px solid black; font-family: monospace; padding: 2px">
    <span style="color: darkred;">T14:</span>
    <span style="color: black;">{{msg.payload.T14}} K</span>
  </div>
  
  <div style="position: absolute; top: 637px; left: 280px; font-size: 10px; font-weight: bold; background-color: white; border: 1px solid black; font-family: monospace; padding: 2px">
    <span style="color: darkred;">T15:</span>
    <span style="color: black;">{{msg.payload.T15}} K</span>
  </div>
  
  <div style="position: absolute; top: 594px; left: 347px; font-size: 10px; font-weight: bold; background-color: white; border: 1px solid black; font-family: monospace; padding: 2px">
    <span style="color: darkred;">T16:</span>
    <span style="color: black;">{{msg.payload.T16}} K</span>
  </div>
  
  <div style="position: absolute; top: 521px; left: 317px; font-size: 10px; font-weight: bold; background-color: white; border: 1px solid black; font-family: monospace; padding: 2px">
    <span style="color: darkred;">T17:</span>
    <span style="color: black;">{{msg.payload.T17}} K</span>
  </div>
  
  <div style="position: absolute; top: 492px; left: 317px; font-size: 10px; font-weight: bold; background-color: white; border: 1px solid black; font-family: monospace; padding: 2px">
    <span style="color: darkred;">T18:</span>
    <span style="color: black;">{{msg.payload.T18}} K</span>
  </div>
  
  <div style="position: absolute; top: 378px; left: 322px; font-size: 10px; font-weight: bold; background-color: white; border: 1px solid black; font-family: monospace; padding: 2px">
    <span style="color: purple;">XePump:</span>
    <span style="color: black;">{{msg.payload.XePump}} Volts</span>
  </div>
  
  <div style="position: absolute; top: 150px; left: 220px; font-size: 10px; font-weight: bold; background-color: white; border: 1px solid black; font-family: monospace; padding: 2px">
    <span style="color: black;">Pneumatic Valve:</span>
    <span style="color: {{msg.payload['Pneumatic Valve'] === 'OPEN' ? 'red' : 'green'}};">
    {{msg.payload["Pneumatic Valve"]}}
  </span>
  </div>
 </div>
```

