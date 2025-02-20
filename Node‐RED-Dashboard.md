# Accessing Node-RED Dashboard

To access Node-RED Dashboard you need to open [http://localhost:1880/ui](http://localhost:1880/ui)

# Installation 
* install the node-red-dashboard package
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

* Button: Configurable with Material or Font Awesome icons, with customizable colors and backgrounds. If set to a single width, the icon takes precedence.
* Switch: Supports different icons and colors based on the state.
* Slider: A horizontal slider with adjustable step sizes.
* Numeric Input: A number input widget with increment and decrement buttons.
* Dropdown: A selection widget supporting multiple label-value pairs, with options dynamically set via msg.options.
* Form: A composite widget that gathers multiple inputs and submits them as a single message.

## Display & Visualization Widgets

* Text: A read-only widget for displaying static or dynamic text values.
* Text Input: A user input field that supports text, password, email, and color modes.
* Gauge: Available in four styles—standard gauge, donut , compass, and wave. Has custom color ranges.
* Chart: Supports line, bar, and pie charts, with customizable X-axis labels using date formatter strings.
* Notification: Displays alerts as toast pop-ups or dismissible alert boxes. Can be targeted to specific users.

# Passing dynamic data
* Each dashboard node passes incoming messages and updates based on the msg.payload value.
* msg.payload is used for real-time data updates, so widgets update dynamically when receiving new messages.
* Types of properties that can be passed are:
Boolean
Number 
String
Array 
Object 
Null


# Customization





