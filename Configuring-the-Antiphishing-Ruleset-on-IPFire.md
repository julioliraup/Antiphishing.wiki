> Test new version
<img width="500" alt="IPFire Intrusion Prevention System" src="https://github.com/user-attachments/assets/73902f43-5227-40aa-b00e-f1775095ff23" />


This guide provides a step-by-step procedure for configuring the **julioliraup/Antiphishing** ruleset in the IPFire Intrusion Prevention System (IPS).

IPFire uses **Suricata** as its IDS/IPS engine. The Antiphishing Ruleset provides detection rules for phishing-related infrastructure, including DNS, TLS, HTTP and IPv4 traffic.

> **Note:** The ruleset is continuously updated. Using IPFire's automatic update mechanism is recommended whenever available.

---

## 1. Enable the Intrusion Prevention System

Open the IPFire WebGUI and navigate to:

**Firewall → Intrusion Prevention**

<img width="500" alt="IPFire Intrusion Prevention System" src="https://github.com/user-attachments/assets/25ae289f-ae5d-4dbc-a9bf-15045b429121" />

On the main page:

1. Enable **Enable Intrusion Prevention System**.
2. Under **Monitored Interfaces**, select the interfaces that should be inspected.
3. For a traditional deployment, **RED** and **GREEN** are normally sufficient.
4. Save/apply the configuration if required by your IPFire version.

> The IPS only inspects traffic from the selected zones. Traffic from deselected interfaces will not be inspected by the IPS.

---

## 2. Add the Antiphishing Ruleset

On the **Intrusion Prevention System** page, locate the **Rulesets** section and click:

**Add provider**

<img width="500" alt="IPFire Add Provider" src="https://github.com/user-attachments/assets/2363e4b0-409a-4acf-857e-845118fa3efc" />


On the **Provider settings** page, select:

Provider: julioliraup/Antiphishing


Keep:

Enable automatic updates: enabled


During the initial deployment, it is recommended to enable:

Monitor traffic only: enabled


The **Monitor traffic only** mode allows the administrator to observe alerts without blocking traffic. This is particularly useful during the initial ruleset validation and for identifying potential false positives.

Click:

**Add**

---

## 3. Verify the provider

After adding the provider, return to:

**Firewall → Intrusion Prevention**

The provider should now appear in the **Rulesets** section.

Check the following:

- Provider: `julioliraup/Antiphishing`
- Automatic updates: enabled
- Ruleset status
- Last update time

IPFire allows administrators to select which rulesets are active and customize individual rules through the ruleset customization interface.

---

## 4. Enable the rules

After the provider has been loaded, open the ruleset customization page.

Select the rules provided by:

julioliraup/Antiphishing


and apply the changes.

> **Important:** Do not disable the provider or its rules simply because there is currently no matching traffic. The absence of alerts does not mean that the ruleset is not working.

---

## 5. Monitor-only mode

During the initial deployment, we recommend keeping:

Monitor traffic only


enabled.

In this mode, Suricata continues to inspect traffic and generate events, but IPFire does not automatically block packets considered suspicious.

This allows you to evaluate:

- alert volume;
- false positives;
- performance impact;
- compatibility with services used on the network.

After validating the ruleset behavior, monitor-only mode can be disabled so that the IPS can enforce blocking actions.

---

## 6. Automatic updates

The **Antiphishing Ruleset** is regularly updated with new phishing indicators.

Keep:

Enable automatic updates


enabled so IPFire can automatically update the provider.

The ruleset uses threat intelligence related to phishing, suspicious domains and newly observed infrastructure. The project also maintains datasets associated with the rules, therefore the complete ruleset distribution should be used when supported by the provider.

---

## 7. Verification

After installation, verify that:

1. The **Intrusion Prevention System** is enabled.
2. The desired interfaces are selected.
3. `julioliraup/Antiphishing` appears in the provider list.
4. The provider was successfully updated.
5. The rules are enabled.
6. Suricata is generating events normally.

During the initial deployment, monitor IPS events and check for potential false positives.

> **Important:** Always test blocking rules in an authorized environment. Do not use real malicious domains or indicators as test targets.

---

## 8. Ruleset structure

The Antiphishing Ruleset consists of multiple components.

The distribution includes, among others:

antiphishing.rules phishing.lst phishing_ip.lst antiphishing.rules.md5


The rules use the associated datasets for detection of:

- DNS;
- TLS/SNI;
- HTTP;
- IPv4 traffic.

TLS detection uses information available during the TLS handshake, such as **SNI**, and does not require HTTPS decryption.

---

## 9. Troubleshooting

If the provider does not appear in the list:

1. Check the installed IPFire version.
2. Verify that the installed version contains the `julioliraup/Antiphishing` provider.
3. Check IPFire Internet connectivity.
4. Review IPS/Suricata logs.
5. Verify that the ruleset download completed successfully.

If the provider is listed but no rules are loaded, verify that the complete ruleset distribution was downloaded and that the required datasets are available.

---

## 10. Conclusion

After configuration, IPFire can use the **Antiphishing Ruleset** together with Suricata to detect traffic associated with phishing infrastructure.

The recommended initial configuration is:

IPS: Enabled Monitored interfaces: RED + GREEN Automatic updates: Enabled Monitor traffic only: Enabled


After validating alerts and potential false positives, monitor-only mode can be disabled to allow the IPS to actively enforce blocking.