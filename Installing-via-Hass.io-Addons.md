# Installation via Hass.io Addons

HACC can be run via the Hass.io Addon system. This is the preferred method of running HACC, as it ensures your config file is retained, and makes upgrades much easier to maintain.

## Installation

1. Navigate to the **Supervisor** tab in Home Assistant. (*Note: For older versions, this tab may be called "Hass.io".*)
2. Click the **Add-on Store** tab, and in the box that says *Add new repository by URL*, enter this custom URL:  
   `https://github.com/qJake/hassio-addon-repository`
3. Press **Add**.
4. Scroll to the very bottom, and you should see a section called **qJake's Hass.io Add-ons**, with a single app underneath called **HA Command Center**. Click this add-on.
5. Click **Install**.
6. Be patienet - the installation process can take some time!
7. When done, customize the port number if you'd like, and then press **Start** at the top.
8. Wait a moment, scroll to the bottom, and press **Refresh** on the Log screen. You should see the "HACC" ASCII art indicating that HACC is now running!