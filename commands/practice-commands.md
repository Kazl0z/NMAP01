# Beginner Nmap Practice Commands

Run these only against `127.0.0.1` or a lab VM/device you own or have explicit permission to assess. For a VM, use its confirmed private IP on your isolated lab network.

## 1. Check Nmap
```bash
nmap --version
nmap --help
```

## 2. Discover your own lab host
```bash
nmap -sn 127.0.0.1
```
For a separate authorized VM, replace `LAB_VM_IP` with its confirmed private IP:
```bash
nmap -sn LAB_VM_IP
```

## 3. Check a small set of ports on your own target
```bash
nmap -p 22,80,443 127.0.0.1
```
Or use your authorized VM's private IP in place of `127.0.0.1`.

## 4. Identify services on selected ports
```bash
nmap -sV -p 22,80,443 127.0.0.1
```

## 5. Save your real output
```bash
mkdir -p evidence/scan-outputs
nmap -sV -p 22,80,443 127.0.0.1 -oN evidence/scan-outputs/localhost-services.txt
nmap -sV -p 22,80,443 127.0.0.1 -oX evidence/scan-outputs/localhost-services.xml
```
For an authorized VM, substitute its private IP and choose a filename that does not expose sensitive details.

## 6. Review
Record which selected ports were open, closed, or filtered; which services were identified; and what the results do and do not prove. Do not infer a vulnerability from an open port or service name alone.
