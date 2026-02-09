# 01. Overview
System_OS is a localized environmental monitoring and automation framework. It is designed to bridge the gap between biological growth and digital precision. By utilizing a "Flip-Column" interface and a centralized Node Management hub, users can oversee spectral data, irrigation states, and root health in real-time.

# 02. Architecture
## The system operates on a Client-Node-Cloud tri-factor:

1.The Interface: A glass-morphism dashboard with 100% mobile responsiveness.

2.The Backend: Powered by Supabase for real-time data streaming and secure user authentication.

3.The Nodes: ESP32/Arduino-based hardware that transmits RH (Relative Humidity) and moisture data via MAC address linking.

# 03. Hardware Integration (Link Node)
## To add a new biological asset to the grid, navigate to the Central Hub:

1.MAC_ADDR: Enter the unique hardware identifier of your sensor node.

2.Authorization: Ensure your USER_ID is active before linking.

3.Sync: Once linked, the node will appear in the dashboard list with a live telemetry feed.

# 04. Interface Features
Feature | Description
-- | --
Spectral Data | Visual feedback via the 6-column interactive gallery.
Root Access | Flip cards reveal the hidden "Back-End" status of specific garden sectors.
Smart Irrigation | Logic-based triggers for water delivery (v2.0.4).
Dynamic Sidebar | A focus-locked navigation panel that expands for data entry and collapses for observation.
