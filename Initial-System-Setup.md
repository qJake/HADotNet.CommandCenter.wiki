After installing and running your HACC instance, you'll be presented with the system setup page.

You'll need to fill out your **Home Assistant Base URL** and generate yourself a **Long-Lived Access Token**.

![system-setup](https://github.com/qJake/HADotNet.CommandCenter/blob/master/Assets/wiki/system-setup.png)

**Base URL**: (*For Non-Supervisor/Addon Installations Only*) This is your Home Assistant URL. It can be a publicly accessible URL, or a private URL as long as HACC can reach it over the local network at that IP address or DNS name.

**Long-Lived Access Token**: Generate this via the following instructions:
1. Navigate to Home Assistant > Your User Account (very bottom link in the sidebar)
1. Scroll to the very bottom and find the *Long-Lived Access Tokens* section
1. Click **Create Token**
1. Give it a descriptive name, like **HA Command Center**. (The name can be whatever you'd like.)
1. Copy and paste the token value into HACC.

After pressing **Save Settings**, you can now proceed to create some tiles!