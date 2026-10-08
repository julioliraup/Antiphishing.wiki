# Antiphishing — Open-Source Phishing Intelligence for Suricata

Antiphishing is an open-source phishing intelligence and Suricata detection ruleset designed for network-level phishing detection.

The project combines known phishing indicators, domain intelligence and Newly Registered Domain (NRD) analysis to generate detection content for DNS, TLS, HTTP and IPv4 traffic.

<img height="350" alt="antiphishing work" src="https://github.com/user-attachments/assets/748967ce-4bd9-4963-9b2a-d8f635a107dd" />

> **Detection engine:** Suricata  
> **Threat intelligence:** phishing feeds, domain analysis and NRD candidate intelligence  
> **Detection coverage:** DNS · TLS · HTTP · IPv4

---

# How Antiphishing Works

Antiphishing separates **threat intelligence generation** from **network traffic inspection**.

Antiphishing generates and maintains the detection content. **Suricata is the IDS/IPS engine responsible for inspecting network traffic and evaluating the rules and datasets.**

---

# Detection Coverage

## DNS

DNS queries can be inspected using:

```text
dns.query
```

The Antiphishing dataset allows Suricata to identify suspicious domains during DNS resolution.

## TLS

TLS traffic can be inspected through the Server Name Indication (SNI):

```text
tls.sni
```

This allows domain-based phishing detection without requiring HTTPS payload decryption.

> **Important:** Antiphishing does not decrypt HTTPS traffic. TLS detection is based on information available to Suricata, such as the TLS SNI.

## HTTP

The ruleset also contains HTTP detection signatures.

HTTP inspection applies when the relevant HTTP traffic and application-layer information are visible to Suricata.

> Detection capabilities depend on the traffic visibility and deployment mode of Suricata.

## IPv4

The ruleset can also detect traffic associated with known suspicious IPv4 addresses using Suricata's dataset functionality.

The IPv4 intelligence is maintained separately from the domain dataset and is evaluated against IPv4 traffic.

Conceptually:

```text
IPv4 Traffic
     ↓
IPv4 address extraction
     ↓
IPv4 dataset
     ↓
Suricata
     ↓
Alert
```

The IPv4 dataset uses Suricata's IPv4 dataset type and `load` mechanism, allowing the associated address intelligence to be distributed with the ruleset.

> IPv4 detection identifies traffic involving addresses present in the dataset. It does not, by itself, establish that every service or resource hosted at an address is malicious.

---

# Threat Intelligence

Antiphishing combines multiple sources and techniques to improve phishing detection coverage.

## Phishing Intelligence

Known phishing indicators can be obtained from external threat intelligence feeds and processed into Suricata detection content.

## Domain Intelligence

Domain characteristics can be analyzed to identify suspicious infrastructure and potential impersonation attempts.

## Newly Registered Domain Intelligence

Newly Registered Domains (NRD) are monitored to identify domains that may represent emerging phishing infrastructure.

NRD analysis is a **candidate-generation mechanism**, not a definitive malicious-domain verdict.

The analysis can consider signals such as:

- Typosquatting
- Homoglyphs
- Suspicious keywords
- Domain similarity
- Other characteristics associated with potential phishing infrastructure

Domains that meet the defined criteria are classified as:

> **Suspicious NRD Candidates**

These candidates are **not automatically considered confirmed malicious domains or Indicators of Compromise (IOCs)**.

The purpose of NRD intelligence is to surface potentially relevant emerging infrastructure for further analysis and validation.

---

# Ruleset and Dataset

The Antiphishing distribution contains the detection rules and the datasets required by the ruleset.

## `antiphishing.rules`

The ruleset contains signatures covering HTTP traffic as well as dataset-backed DNS, TLS and IPv4 detection.

The DNS and TLS domain rules use the `phishing.lst` dataset. IPv4 detection uses the corresponding IPv4 dataset distributed with the ruleset.

## `phishing.lst`

`phishing.lst` contains phishing domain intelligence used by the dataset-backed DNS and TLS rules.

The dataset is loaded directly by the rules using Suricata's `load` mechanism.

Conceptually:

```text
antiphishing.rules
        +
phishing.lst
        ↓
     Suricata
```

This allows the ruleset to distribute its associated dataset together with the rules instead of requiring a separate dataset declaration in `suricata.yaml`.

## IPv4 Dataset `phishing_ip.lst`

The IPv4 detection rules use a dedicated IPv4 dataset containing suspicious IP addresses.

Conceptually:

```text
IPv4 Dataset
     ↓
dataset:isset
     ↓
Suricata IPv4 traffic
     ↓
Detection
```

The IPv4 dataset is loaded directly by the associated rule using Suricata's `load` mechanism.

This keeps IP-based intelligence distributed with the ruleset and avoids requiring a separate manual dataset declaration when the deployment supports the bundled dataset layout.

## Integrity Verification

The distribution also provides:

```text
antiphishing.rules.md5
```

for integrity verification.

## Distribution Archive

The complete distribution is available as:

```text
https://github.com/julioliraup/Antiphishing/raw/refs/heads/main/antiphishing.tar.gz
```

The archive contains the files required by the ruleset.

## Direct Rules File

```text
https://github.com/julioliraup/Antiphishing/raw/refs/heads/main/antiphishing.rules
```

> When installing the ruleset, make sure that the associated datasets are also available when using the dataset-backed DNS, TLS and IPv4 rules.

---

# Updating and Reloading

Antiphishing continuously generates updated detection content as new intelligence becomes available.

The process responsible for generating the ruleset and the process responsible for loading it into a running Suricata instance are separate.

```text
Threat Intelligence
        ↓
Antiphishing Update Process
        ↓
antiphishing.rules
phishing.lst
IPv4 dataset
        ↓
Deployment Platform
        ↓
Suricata
```

Updating the files on disk does not necessarily replace a dataset that has already been loaded into a running Suricata process.

Depending on the deployment environment and Suricata reload mechanism, a full Suricata restart may be required for updated datasets to be loaded.

See the platform-specific integration guides for details.

---

# Integration Guides

Antiphishing can be deployed in different environments running Suricata.

## GNU/Linux

[Configuration Ruleset on GNU/Linux](https://github.com/julioliraup/Antiphishing/wiki/Configuration-Ruleset-on-GNU-Linux)

## pfSense

[Configuration Ruleset on pfSense](https://github.com/julioliraup/Antiphishing/wiki/Configuration-Ruleset-on-pfSense)

## OPNsense

[Quick Guide: Installing Antiphishing on OPNsense](https://github.com/julioliraup/Antiphishing/wiki/Quick-Guide:-Installing-Antiphishing-on-OPNsense-(-=-26.7.2))

## IDSTower

[Configuration: Antiphishing Ruleset on IDSTower](https://github.com/julioliraup/Antiphishing/wiki/Configuration:-Antiphishing-Ruleset-on-IDSTower)

## ClearOS

[Configuration Ruleset on ClearOS](https://github.com/julioliraup/Antiphishing/wiki/Configuration-Ruleset-on-cearos)

## IPFire

[Configuring the Antiphishing Ruleset on IPFire](https://github.com/julioliraup/Antiphishing/wiki/Configuring-the-Antiphishing-Ruleset-on-IPFire)

---

# Verification

After installation, verify that Suricata accepts the ruleset configuration:

```bash
suricata -T -c /path/to/suricata.yaml
```

Configuration validation alone does not guarantee that a dataset contains the expected indicators.

Where possible, verify that:

1. `antiphishing.rules` is loaded.
2. The required datasets are available at the expected paths.
3. The datasets are successfully loaded.
4. The expected SIDs are active.
5. Suricata generates an alert when a controlled test indicator is queried or contacted.

> Always perform testing in an authorized environment.

---

# REST API

The Antiphishing project provides a public API for querying phishing intelligence and detection information.

See:

[REST API](https://github.com/julioliraup/AT/wiki/REST-API-USE)

API capacity is subject to infrastructure and provider rate limits.

---

# Submit a Vector

Have you identified a phishing domain or another relevant threat vector?

You can submit intelligence to the project:

[Submit a Vector](https://github.com/julioliraup/Antiphishing/issues/new?q=state%3Aopen+label%3A%22Phishing+Vector%22)

Submitted intelligence can contribute to future detection coverage after analysis and validation.

---

# Contributing

Antiphishing is an open-source project and contributions are welcome.

You can contribute through:

- Detection engineering
- Threat intelligence
- False-positive reports
- New phishing vectors
- Documentation
- Code
- Testing
- Integration guides

See:

[Contributing](https://github.com/julioliraup/Antiphishing/wiki/CONTRIBUTING.md)

---

# Funding and Sustainability

Antiphishing is maintained as open-source security infrastructure.

Keeping the project continuously updated requires external services and infrastructure, including:

- Threat intelligence APIs
- Domain analysis services
- NRD processing
- Hosting
- Public API infrastructure
- Dashboard infrastructure
- Research and development
- Continuous maintenance

As the public intelligence platform grows, API rate limits and infrastructure capacity can limit the amount of intelligence that can be processed and exposed.

## Your contribution helps expand

```text
CTI API Capacity
       ↓
More Domain Analysis
       ↓
More Intelligence
       ↓
More Detection Content
       ↓
Better Open-Source Protection
```

If you want to help keep the project running and expand its capabilities:

[Support Antiphishing](https://github.com/sponsors/julioliraup)

---

# Project Resources

- [GitHub Repository](https://github.com/julioliraup/Antiphishing)
- [Dashboard](https://julioliraup.github.io/AT/)
- [REST API](https://github.com/julioliraup/AT/wiki/REST-API-USE)
- [Submit a Vector](https://github.com/julioliraup/Antiphishing/issues/new?q=state%3Aopen+label%3A%22Phishing+Vector%22)
- [Contributing](https://github.com/julioliraup/Antiphishing/wiki/CONTRIBUTING.md)
- [Funding](https://github.com/sponsors/julioliraup)
