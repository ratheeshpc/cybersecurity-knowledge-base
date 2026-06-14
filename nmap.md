Scan a /24 subnet for live hosts:
	nmap -sn 192.168.1.0/24
Scan a single IP or Hostname:
	nmap 192.168.1.50
Scan specific ports (e.g., SSH, HTTP, HTTPS):
	nmap -p 22,80,443 192.168.1.50
Scan the entire port range (all 65,535 ports):
	nmap -p- 192.168.1.50
Service Version Detection
	nmap -sV 192.168.1.50
OS Fingerprinting 
	sudo nmap -O 192.168.1.50
Aggressive Scan
	sudo nmap -A 192.168.1.50
Normal Text Format
	nmap -oN internal_scan.txt 192.168.1.0/24
XML Format
	nmap -oX internal_scan.xml 192.168.1.0/24
