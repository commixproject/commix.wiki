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
| [**commix-testbed**](https://github.com/commixproject/commix-testbed) | Official testbed for [Commix](https://github.com/commixproject/commix), a tool for automating command injection attacks. |
| [**Damn Vulnerable Web App (DVWA)**](http://www.dvwa.co.uk/) | A PHP/MySQL app with classic vulnerabilities like command injection, SQLi, XSS, and CSRF. Highly configurable security levels. |
| [**Damn Vulnerable Web Services (DVWS)**](https://github.com/snoopythesecuritydog/dvws) | A RESTful API testing ground for classic web service vulnerabilities including command injection. |
| [**Damn Small Vulnerable Web (DSVW)**](https://github.com/stamparm/DSVW) | Lightweight Python-based vulnerable web application with minimal setup for fast testing. |
| [**Damn Vulnerable GraphQL Application (DVGA)**](https://github.com/dolevf/Damn-Vulnerable-GraphQL-Application) | Targets GraphQL-specific vulnerabilities including potential command injection vectors via resolvers. |
| [**Damn Vulnerable Web Sockets (DVWS)**](https://github.com/interference-security/DVWS) | Focuses on insecure WebSocket implementations; includes injection flaws and bypass challenges. |
| [**Xtreme Vulnerable Web Application (XVWA)**](https://github.com/s4n7h0/xvwa) | Covers multiple OWASP Top 10 categories with injection-prone modules in a modern UI. |
| [**Extreme Vulnerable Node Application (XVNA)**](https://github.com/vegabird/xvna) | Node.js-based app that includes vulnerable API routes and shell execution scenarios. |
| [**Mutillidae (OWASP)**](https://www.owasp.org/index.php/Category:OWASP_Mutillidae) | A feature-rich app with server-side command injection lessons under both HTTP GET and POST. |
| [**VulnerableApp (OWASP)**](https://github.com/SasanLabs/VulnerableApp/) | A modern OWASP-backed tool with detailed vulnerability simulations, including CI. |
| [**bWAPP: bee-box (v1.6)**](http://www.itsecgames.com/) | A VM-based environment with a wide range of bugs, including OS command injection. |

---

## Vulnerable Virtual Machines

| Virtual Machine | Description |
|-----------------|-------------|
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

## CTF Challenges

| Challenge | Description |
|-----------|-------------|
| [**command-line-security-300 (CTF)**](https://github.com/ctfs/write-ups-2015/tree/bb4cfa25cf58f93a006ee75c33410e95fed211e3/school-ctf-winter-2015/exploit/command-line-security-300) | A challenge focused specifically on bypassing command-line restrictions and injection vectors. |
| [**YesWeHack Dojo #30: Terminal Isolation**](https://dojo-yeswehack.com/challenge-of-the-month/Dojo-30) | A `sprintf`/`escapeshellarg` re-quoting flaw lets `$(...)` command substitution survive inside an `echo` command, gated by a filter blocking quotes/backticks/braces and requiring the whole argument stay whitespace-free. |
| [**YesWeHack Dojo #36: Shell Escape**](https://www.yeswehack.com/dojo/dojo-ctf-challenge-winners-36) | Chained broken access control (SQL `LIKE` wildcard bypass) and OS command injection, gated by a filter blocking every letter plus `_*^@%+=:,./-`.|
| [**YesWeHack Dojo #41: Ruby Treasure**](https://www.yeswehack.com/dojo/dojo-ctf-challenge-winners-41) | A filename filter matches `^[a-zA-Z0-9_-]+$` per line rather than across the whole string, so one clean line anywhere in a multi-line value is enough; Ruby's `IO.read` runs the rest as a shell command when the value starts with `\|`. |
| [**YesWeHack Dojo #46: Ghost Whisper**](https://www.yeswehack.com/dojo/dojo-challenge-solution-46) | A `str.replace("'", "_")` filter runs before `unicodedata.normalize("NFKC", ...)`, letting a fullwidth apostrophe survive the replace and fold back into a real `'` that closes the quote the value is wrapped in. |
| [**Root-Me: Command injection - Filter bypass**](https://www.root-me.org/en/Challenges/Web-Server/Command-injection-Filter-bypass) | A `preg_replace()` blacklist strips `\ $ | \` ; & < > ]` outright, so neither command-substitution syntax POSIX shell has survives - only a bare newline still separates commands. |
| [**Root-Me: PHP - Eval-hard**](https://www.root-me.org/en/Challenges/Web-Server/PHP-Eval-hard) | A `preg_match('/[a-zA-Z]/', ...)` filter rejects any letter at all before `eval()` - function names included, reached instead through octal-escaped strings decoded only once the check has already passed. |
| [**OverTheWire: Natas Level 16**](https://overthewire.org/wargames/natas/natas16.html) | A blacklist blocks `; | & \` ' "` but not `$`, `(`, `)` or `>` - `$(...)` expands inside the sink's own double-quoted `grep` argument, and a redirect leaves nothing for the search to answer with directly. |
| [**DVWA: Command Injection ("high")**](https://github.com/digininja/DVWA) | A blacklist strips `& ; - $ ( ) \`` and `\| ` (pipe-then-space) by exact substring - a bare pipe or a newline still chains a command, and stripping `-`/`$` everywhere breaks `test -eq` and most output-reading techniques along with the separators it targets. |


---

## Tools and labs for testing

| Tool / Lab | Description |
|------------|-------------|
| [**w3af-moth**](https://github.com/andresriancho/w3af-moth/) | A vulnerability and exploitation testbed used with w3af; includes CI vectors. |
| [**lfi-labs**](https://github.com/paralax/lfi-labs/) | While focused on LFI, several exercises tie into command execution via LFI-to-RCE chains. |
| [**Testsparker**](http://php.testsparker.com/) | Online PHP-based vulnerable testbed with command injection and file upload vulnerabilities. |

---

> **Use these environments responsibly and only in isolated or authorized settings.** They are intended for ethical hacking, education, and security research.
