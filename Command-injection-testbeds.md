This is a **curated collection of deliberately vulnerable web applications and virtual machines** (VMs) specifically designed to simulate real-world **command injection** attack scenarios. It serves as a practical, hands-on resource for:

- **Security professionals** looking to sharpen exploitation techniques  
- **Penetration testers** seeking realistic lab environments  
- **Developers** aiming to understand and mitigate command injection vulnerabilities  

Each entry in this list contains known command injection flaws - some standalone, others part of broader vulnerability suites - allowing users to explore:

- Detection of command injection vectors  
- Filter bypass and obfuscation techniques  
- Reverse and bind shell payloads  
- Mitigation and patching strategies  

---

## Applications with known command injection flaws

| Application | Description |
|------------|-------------|
| [**Damn Vulnerable Web App (DVWA)**](http://www.dvwa.co.uk/) | A PHP/MySQL app with classic vulnerabilities like command injection, SQLi, XSS, and CSRF. Highly configurable security levels. |
| [**Damn Vulnerable Web Services (DVWS)**](https://github.com/snoopythesecuritydog/dvws) | A RESTful API testing ground for classic web service vulnerabilities including command injection. |
| [**Damn Small Vulnerable Web (DSVW)**](https://github.com/stamparm/DSVW) | Lightweight Python-based vulnerable web application with minimal setup for fast testing. |
| [**Damn Vulnerable GraphQL Application (DVGA)**](https://github.com/dolevf/Damn-Vulnerable-GraphQL-Application) | Targets GraphQL-specific vulnerabilities including potential command injection vectors via resolvers. |
| [**Damn Vulnerable Web Sockets (DVWS)**](https://github.com/interference-security/DVWS) | Focuses on insecure WebSocket implementations; includes injection flaws and bypass challenges. |
| [**Xtreme Vulnerable Web Application (XVWA)**](https://github.com/s4n7h0/xvwa) | Covers multiple OWASP Top 10 categories with injection-prone modules in a modern UI. |
| [**Mutillidae (OWASP)**](https://www.owasp.org/index.php/Category:OWASP_Mutillidae) | A feature-rich app with server-side command injection lessons under both HTTP GET and POST. |
| [**VulnerableApp (OWASP)**](https://github.com/SasanLabs/VulnerableApp/) | A modern OWASP-backed tool with detailed vulnerability simulations, including CI. |
| [**bWAPP: bee-box (v1.6)**](http://www.itsecgames.com/) | A VM-based environment with a wide range of bugs, including OS command injection. |

---

## Vulnerable Virtual Machines

| VM / CTF Name | Description |
|---------------|-------------|
| [**Persistence**](https://www.vulnhub.com/entry/persistence-1,103/) | Realistic OS command injection scenario via custom admin panels. |
| [**Pentester Lab: Web For Pentester**](https://www.vulnhub.com/entry/pentester-lab-web-for-pentester,71/) | Classic web app security lab with command injection exercises. |
| [**Pentester Lab: CVE-2014-6271/Shellshock**](https://www.vulnhub.com/entry/pentester-lab-cve-2014-6271-shellshock,104/) | Focused on exploiting Bash-based command injection using Shellshock. |
| [**Pentester Lab: Rack Cookies and Commands injection**](https://pentesterlab.com/exercises/rack_cookies_and_commands_injection/) | Demonstrates command injection through HTTP cookies in a Ruby-based app. |
| [**Command Injection ISO: 1 (Pentester Academy)**](https://www.vulnhub.com/entry/command-injection-iso-1,81/) | Dedicated ISO for mastering command injection via multiple endpoints. |
| [**SpiderLabs MCIR: ShelLOL**](https://github.com/SpiderLabs/MCIR/tree/master/shellol) | Vulnerable mini environment with shell injection bugs designed for automation testing. |
| [**Kioptrix: Level 1.1 (#2)**](https://www.vulnhub.com/entry/kioptrix-level-11-2,23/) | Classic Linux-based CTF challenge VM with web-based command injection paths. |
| [**Kioptrix: 2014 (#5)**](https://www.vulnhub.com/entry/kioptrix-2014-5,62/) | Exploitation includes privilege escalation and web-based injection flaws. |
| [**Acid Server: 1**](https://www.vulnhub.com/entry/acid-server-1,125/) | Includes hidden command injection in upload and diagnostics features. |
| [**Flick: 2**](https://www.vulnhub.com/entry/flick-2,122/) | Vulnerability-rich CTF box with web injection and misconfigurations. |
| [**SickOS: 1.1**](https://www.vulnhub.com/entry/sickos-11,132/) | Focused on realistic enumeration and injection vectors via command execution. |
| [**GracefulSecurity VulnVM**](https://www.gracefulsecurity.com/vulnvm/) | Clean beginner-friendly vulnerable VM designed for various web exploits. |
| [**SecuriCTF**](https://maze.pentest-challenge.co.uk/downloads/securictf.ova) | Modern lab focusing on bypass techniques for common input filtering and injection. |
| [**Bulldog**](https://www.vulnhub.com/entry/bulldog-1,211/) | Includes a vulnerable admin dashboard with injectable command parameters. |

---

## Tools and labs for testing

| Tool / Lab | Description |
|------------|-------------|
| [**w3af-moth**](https://github.com/andresriancho/w3af-moth/) | A vulnerability and exploitation testbed used with w3af; includes CI vectors. |
| [**commix-testbed**](https://github.com/stasinopoulos/commix-testbed) | Official testbed for [Commix](https://github.com/commixproject/commix), a tool for automating command injection attacks. |
| [**command-line-security-300 (CTF)**](https://github.com/ctfs/write-ups-2015/tree/bb4cfa25cf58f93a006ee75c33410e95fed211e3/school-ctf-winter-2015/exploit/command-line-security-300) | A challenge focused specifically on bypassing command-line restrictions and injection vectors. |
| [**lfi-labs**](https://github.com/paralax/lfi-labs/) | While focused on LFI, several exercises tie into command execution via LFI-to-RCE chains. |
| [**Testsparker**](http://php.testsparker.com/) | Online PHP-based vulnerable testbed with command injection and file upload vulnerabilities. |
| [**Extreme Vulnerable Node Application (XVNA)**](https://github.com/vegabird/xvna) | Node.js-based app that includes vulnerable API routes and shell execution scenarios. |

---

> **Use these environments responsibly and only in isolated or authorized settings.** They are intended for ethical hacking, education, and security research.
