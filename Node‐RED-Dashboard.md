# Introduction to Node-RED Dashboard

Node-RED Dashboard is a set of nodes that allows users to create a web-based user interface for monitoring and controlling data flows in Node-RED. It provides various UI components such as buttons, charts, and gauges to visualize and interact with data in real time.

# Accessing Node-RED Dashboard

To access Node-RED Dashboard you need to open [http://localhost:1880/ui](http://localhost:1880/ui)

# Installation 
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
Boolean (true/false values)

- Number (numeric values)
- String (text values)
- Array (lists of values)
- Object (key-value structured data)
- Null (empty or undefined values)




# Customization

* Changing themes and layouts in the Dashboard settings

* Adjusting sizes, colors, values and grouping of UI elements


# Example of Dashboard Usage: Displaying LabJack Temperature Sensor Data

* Install gauge ui node and connect it to the temperature function node

* Install debug node and connect it to the temperature function node

* Customize values, groups, units, range and colors of gauge node

* Deploy all changes

* Activate debug node and start reading debug messages

* Go to http://localhost:1880/ui and check if values displayed on the gauge are the same as the ones you are getting from the debug node for temperature sensor

* Monitor how values dynamically change on dashboard at the same time as they change in msg.payload



![Example of how Dashboard can be used for visualization of sensor's data](http
<img width="550" alt="Screenshot 2025-02-27 at 11 16 18" src="https://github.com/user-attachments/assets/62a424bd-46a3-4449-b1d5-3cd63b1ea2e0" />
s://tech.scargill.net/wp-content/uploads/2018/04/image.png)
* Resources 



