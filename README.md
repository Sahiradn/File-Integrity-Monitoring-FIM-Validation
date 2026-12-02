# File Integrity Monitoring (FIM) Validation

## Objective
Validate real-time File Integrity Monitoring (FIM) on the `BEKI-Linux` endpoint (`192.168.183.129`) using Wazuh `syscheck` to detect unauthorized file modifications and deletions in monitored directories.

### Skills Learned
- Configuring and validating Wazuh FIM (`<syscheck>`) with real-time directory monitoring (`realtime="yes"`).
- Simulating file tampering (`modified` and `deleted` events) to verify detection fidelity.
- Analyzing FIM alerts (`Rule 550` for checksum changes and `Rule 553` for file deletions) and inspecting hash/metadata changes.

### Tools Used
- Wazuh SIEM & Threat Hunting (`syscheck`)
- Ubuntu Linux (`BEKI-Linux`)
- Wazuh Agent (`wazuh-agent.service`)

## Steps

*Ref 1: FIM Configuration in `ossec.conf` (`BEKI-Linux`)*
<img width="1003" height="559" alt="image" src="https://github.com/user-attachments/assets/9a260f5c-63c1-4804-99c0-ea5cdea0e8ac" />

Confirms that FIM is enabled (`<disabled>no</disabled>`) and configured to monitor `/opt/TEST-data` in real time alongside system directories.


*Ref 2: Simulated File Creation, Modification, and Deletion*
<img width="811" height="252" alt="image" src="https://github.com/user-attachments/assets/d244cbc8-84a9-4754-a03f-ca18d5185d4a" />
Demonstrates realistic file integrity changes on the target endpoint after applying and restarting the Wazuh agent configuration.



*Ref 3: FIM Alert Detection in Wazuh Threat Hunting*
<img width="1853" height="641" alt="image" src="https://github.com/user-attachments/assets/f699d3a6-09db-49cb-b948-99a42fd415ef" />
Verifies that Wazuh captured both the file modification (`Rule 550`, Level 7) and subsequent file deletion (`Rule 553`, Level 7) on `/opt/TEST-data/sampling.txt`.



*Ref 4: FIM Event Detail & Integrity Metadata Inspection*

<img width="891" height="703" alt="image" src="https://github.com/user-attachments/assets/1042a103-3e56-4891-b851-b8ef5c193d75" />
<img width="917" height="754" alt="image" src="https://github.com/user-attachments/assets/e12dafb6-a8d0-4399-b286-ae5a1a73cdc8" />

These pictures show a real-time File Integrity Monitoring (FIM) alert triggered on `BEKI-Linux` (`192.168.183.129`) at `Dec 1, 2026 @ 15:46:55.083` when `/opt/TEST-data/sampling.txt` was deleted. Detected under `Rule 553` (*File deleted.*, Level `7`, decoder `syscheck_deleted`), the event captures file metadata (`size: 17`, `perm: rw-r--r--`, `uname: root`, MD5/SHA1/SHA256 hashes) and maps the activity to MITRE ATT&CK techniques *File Deletion* and *Data Destruction*.



<img width="918" height="802" alt="image" src="https://github.com/user-attachments/assets/2a49b9e5-9234-452b-ab9e-981f64962800" />
<img width="921" height="765" alt="image" src="https://github.com/user-attachments/assets/87486c24-e6c5-4907-b40e-e3b8b1d7b36e" />

These pictures show a real-time File Integrity Monitoring (FIM) alert triggered on `BEKI-Linux` (`192.168.183.129`) when `/opt/TEST-data/sampling.txt` was modified (`Dec 1, 2026 @ 15:46:06.000`). Detected under `Rule 550` (*Integrity checksum changed.*, decoder `syscheck_integrity_changed`), the event records before-and-after file attributes—including file size changing from `13` to `17` bytes (`syscheck.size_before` to `syscheck.size_after`) along with updated MD5, SHA1, and SHA256 checksums.
