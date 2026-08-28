<img height="400" alt="Quick Guide: Installing Antiphishing on OPNsense (>= 26.7.2)" src="https://github.com/user-attachments/assets/08319f32-2b42-4b0f-ba4a-1c7b15f120ba"/>

> **CATION:** Rules type enable: HTTP and IPv4

### 1. Update the System via GUI
1. Log into your OPNsense web interface.
2. Navigate to **System > Firmware > Status**.
3. Click **Check for updates** and run the update to ensure your system is running version 26.7.2 or higher.

### 2. Install the Antiphishing Content Package
1. Navigate to **System > Firmware > Plugins**.
2. In the search/filter bar, type `antiphishing`.
3. Locate the **`os-intrusion-detection-content-at-antiphishing`** package.
4. Click the plus icon (`+`) on the right side to install it.

<img alt="Opnsense install julioliraup/Antiphishing open source threat intelligence" src="https://github.com/user-attachments/assets/67cfd2ef-d29f-49f0-8120-9a99d5227ddd" />

### 3. Configure and Enable in Intrusion Detection
1. Once installed, go to **Services > Intrusion Detection > Administration**.
2. Click on the **Download** tab.
3. Locate the **Antiphishing** ruleset in the list.
4. Select it to check/enable the ruleset.
5. Click the **Download & Update Rules** button.
6. Make sure your overall **Intrusion Detection** service is checked as **Enabled** and click **Apply**.

<img alt="Opnsense install julioliraup/Antiphishing open source threat intelligence Intrusion Detection Services OPNsense internal" src="https://github.com/user-attachments/assets/eecd8331-037b-4fe7-82f5-41f91768cd6d" />

Now test!
