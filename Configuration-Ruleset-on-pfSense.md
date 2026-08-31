### 4. Updating the Antiphishing Datasets

The Antiphishing ruleset uses external Suricata datasets for additional IP and domain intelligence. Because pfSense does not currently preserve the `.lst` dataset files when downloading the ruleset through its standard Suricata ruleset mechanism, the datasets must be downloaded separately.

Use the following update script:

[[Antiphishing dataset update script](https://gist.githubusercontent.com/julioliraup/89481fe3c1e923fac817397169cfa7b2/raw/b8486d9d453ef8990de77411616e3a4e417f1b53/antiphishing-update-datasets.sh?utm_source=chatgpt.com)](https://gist.githubusercontent.com/julioliraup/89481fe3c1e923fac817397169cfa7b2/raw/b8486d9d453ef8990de77411616e3a4e417f1b53/antiphishing-update-datasets.sh?utm_source=chatgpt.com)

The script downloads the current datasets directly from the Antiphishing repository and stores them in:

```text
/usr/local/share/suricata/antiphishing-datasets/
```

It maintains the following files:

```text
phishing.lst
phishing_ips.lst
```

You can execute the updater directly from the pfSense shell with (Diagnostics > Command prompt):

```sh
fetch -o - https://gist.githubusercontent.com/julioliraup/89481fe3c1e923fac817397169cfa7b2/raw/b8486d9d453ef8990de77411616e3a4e417f1b53/antiphishing-update-datasets.sh | sh
```

> **Important:** The update script downloads and replaces the dataset files, but **does not restart or reload Suricata**.

This is intentional. pfSense/Suricata has its own service and ruleset management mechanisms, and automatically triggering a reload from an external dataset updater could interfere with normal IDS/IPS operation.

If desired, the script can be scheduled to run periodically from the pfSense CLI/cron environment so that the datasets are kept up to date. The updater itself does not schedule a Suricata reload, leaving that operation under the administrator's control.

After updating the datasets, reload or restart the Suricata interface according to your pfSense configuration if you need the new dataset contents to become active immediately.

### 5. Verifying IPv4 Dataset Detection

The following test demonstrates that the IPv4 dataset is being loaded and queried by Suricata.

Use a destination IP currently present in `phishing_ips.lst` and generate traffic toward it from a monitored client.

<img alt="pfSense Suricata alert showing Antiphishing IPv4 dataset detection" src="PASTE_THE_SCREENSHOT_URL_HERE" />

> *Example Suricata alert showing the Antiphishing IPv4 dataset signature being triggered.*

The alert should contain the Antiphishing IPv4 signature, for example:

```text
AT IP dataset - Phishing
SID: 6000002
```

This confirms that the external `phishing_ips.lst` dataset is available to Suricata and is being evaluated by the corresponding detection rule.

<img alt="Antiphishing pfSense home arpa - Services Suricata Alerts" src="https://github.com/user-attachments/assets/c08b2789-e6e5-4772-bebd-e28bfca9daf0" />


---

### 6. Proof of Concept — HTTP Detection

Test the HTTP detection layer by requesting a known malicious domain included in the Antiphishing intelligence.

<img alt="Antiphishing - Services Suricata Alerts" src="https://github.com/user-attachments/assets/263f49ab-c672-4fe7-90f0-33a4e15fec56" />

> *Screen showing the HTTP request and the corresponding Suricata alert in pfSense.*

From a client machine behind pfSense, request:

```text
http://ww-brasilrodovias.click
```

Then navigate to **Services > Suricata > Alerts** and verify that the request generated an Antiphishing alert.

---

### 7. Conclusion

The pfSense integration currently combines the standard Antiphishing HTTP signatures with the separately maintained IPv4 intelligence dataset.

The dataset updater is intentionally independent from the Suricata service lifecycle. This allows administrators to update the intelligence without an unexpected IDS/IPS reload and leaves service management under pfSense's control.

You can search for individual SIDs and inspect their metadata in the [[Antiphishing Dashboard](https://julioliraup.github.io/AT)](https://julioliraup.github.io/AT).

For information security analysis and project updates in Portuguese, visit [[julioliraup.github.io](https://julioliraup.github.io/)](https://julioliraup.github.io).

Long live free and open-source software!