# Nmap Command Notes

Nmap (Network Mapper) helps administrators and security professionals discover hosts and examine services on systems they are authorized to assess.

- `nmap --version` — displays the installed version.
- `nmap --help` — displays help.
- `-sn` — host discovery without a port scan.
- `-p` — selects specific ports.
- `-sV` — requests service/version identification on open ports.
- `-oN file.txt` — saves normal readable output.
- `-oX file.xml` — saves XML output.

A scan is a snapshot. An `open` port means a service accepted a probe at scan time; it does not by itself prove a vulnerability.
