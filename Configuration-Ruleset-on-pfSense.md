
<img alt=" guide to configure the **julioliraup/Antiphishing**" src="https://github.com/user-attachments/assets/29cdadd1-cfb3-4001-91d3-32a5ad60e61b" />

This manual provides a step-by-step guide to configure the **julioliraup/Antiphishing** ruleset in Suricata on pfSense. Adding this blocklist ensures active network protection against malicious phishing domains.

---

### 1. Adding the Extra Ruleset

To add the custom antiphishing list, you must insert the ruleset URL into the extra rules configuration field.

<img alt="pfSense home arpa - Services Suricata Global Settings Antiphishing" src="https://github.com/user-attachments/assets/f9182948-3a9a-4aed-ac23-c978408e3061" />

> *Screen snippet showing the Suricata configuration page where the extra rule URL/link is added.*

**Steps:**
* Navigate to **Services** > **Suricata** > **Interfaces**.
* Click the **Edit** (pencil) icon on your desired interface.
* Go to the **Rules** tab.
* Look for the custom/extra rules section.
* Set a name. Ex.: `AT`
* Paste the `https://github.com/julioliraup/Antiphishing/raw/refs/heads/main/antiphishing.rules` URL link into the configuration field.
* Check checkbox md5
* Click **Save**.

---

### 2. Updating Rulesets

After adding the external link, you must trigger a manual update to download the new signatures.

<img alt="Antiphishing - pfSense home arpa - Services Suricata Updates" src="https://github.com/user-attachments/assets/494cf7ed-9776-4466-8cf5-aaad0640d973" />

> *Screen snippet of the Suricata Updates tab highlighting the Update Rulesets button.*

**Steps:**
* Navigate to the **Updates** tab in the Suricata top menu.
* Locate the **Update** section.
* Click the **Update Rulesets** button.
* Wait for the status indicator to show completion.

---

### 3. Enabling Ruleset Categories

Once downloaded, you need to verify that the category is loaded and enabled on your interface.

<img alt="Antiphishing - pfSense home arpa - Services Suricata Interface Settings WAN - Categories" src="https://github.com/user-attachments/assets/e43d89eb-2670-48cd-a005-e27203d23380" />

> *Screen snippet of the interface Categories selection list inside Suricata.*

**Steps:**
* Return to **Services** > **Suricata** > **Interfaces** and edit your interface.
* Click on the **Categories** tab.
* Locate the **julioliraup/Antiphishing** ruleset in the category list.
* Check the box to enable it.
* Click **Save** at the bottom of the page.

---

### 4. Proof of Concept (PoC)

Test the detection engine by requesting a known malicious domain included in the list.

<img alt="Antiphishing - Services Suricata Alerts" src="https://github.com/user-attachments/assets/263f49ab-c672-4fe7-90f0-33a4e15fec56" />

> *Screen snippet showing a browser request to the test URL and the resulting signature alert triggered in the pfSense Alerts tab.*

**Steps:**
* From a client machine behind the pfSense, request the domain: `http://ww-brasilrodovias.click`
* Navigate to the **Alerts** tab inside Suricata on pfSense.
* Verify that an alert has been logged for this specific HTTP request.

---

### 5. Conclusion

Now just search for the SIDs in the panel [julioliraup.github.io/AT](https://julioliraup.github.io/AT). For random information security analysis in Portuguese, access [julioliraup.github.io](https://julioliraup.github.io) and long live free software!
