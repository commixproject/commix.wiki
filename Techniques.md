
## Techniques

**Commix** is capable of **detecting** and **exploiting** a wide range of **command injection** vulnerabilities across various scenarios. These techniques are broadly categorized based on how command execution results are observed by the attacker.

### Summary of Injection Techniques

| Type                     | Technique                  | Output Access       | Speed       | Requirements                             |
|--------------------------|----------------------------|----------------------|-------------|-------------------------------------------|
| Results-Based            | Classic                    | Direct (in response) | Fast        | Output must be reflected                  |
| Results-Based            | Shellshock Module          | Direct (via env vars)| Fast        | Bash-based CGI or similar setup           |
| Blind                    | Time-Based                 | Indirect (via timing)| Slow        | Delay observable in response time         |
| Semi-Blind               | File-Based                 | Indirect (via file)  | Moderate    | Writable directory and file access        |
| Semi-Blind               | Tempfile-Based             | Indirect (via timing)| Slow        | Writable temp dir + timing-based readout  |


---

### 1. Results-Based Command Injections

In **results-based** command injection attacks, the response from the target application directly includes the output of the injected command. This makes them the most straightforward and easily verifiable class of injections.

Commix supports the following results-based injection techniques:

#### 1.1 Classic Results-Based Command Injection

The **classic technique** is the most common and direct method of exploiting command injection. It involves injecting malicious payloads using common shell metacharacters such as:

- `;` (command separator)
- `&&` (execute next only if previous succeeds)
- `||` (execute next only if previous fails)
- `|` (pipe output from one command into another)

These operators allow the attacker to either **chain commands** after legitimate ones or **bypass** the original command altogether. When the output is reflected in the web response, the attacker can confirm successful execution immediately.

##### Example Payloads

```bash
?id=1;id
?id=1&&whoami
?id=1|uname -a
```

These techniques are highly effective when:
- Output is echoed in the response
- There is no output filtering or encoding
- The injection point is within a system command context

#### 1.2 Shellshock (Bash Injection) Module

The well-known **Shellshock** vulnerability ([CVE-2014-6271](https://nvd.nist.gov/vuln/detail/CVE-2014-6271)) affects the **Bash shell** used by many Unix-like systems.

Shellshock allows remote attackers to execute arbitrary commands by injecting malicious function definitions into **environment variables**, such as:

- `User-Agent`
- `Referer`
- `Cookie`
- `Host`

When vulnerable CGI scripts or other Bash-executing services process these headers, the injected commands get executed.

##### Example Header Injection

```http
User-Agent: () { :; }; /bin/bash -c 'id'
```

This technique can lead to **unauthenticated remote command execution (RCE)** and is especially dangerous in web server environments where Bash is exposed via CGI.

---

### 2. Blind Command Injections

In **blind command injection** scenarios, the server executes the injected command, but **does not return** the command's output in the HTTP response. Instead, the attacker must infer execution success indirectly.

Commix supports the following blind injection techniques:

#### 2.1 Time-Based Technique (Blind)

This method involves injecting **delay-inducing commands** (e.g., `sleep`, `timeout`) and measuring the **server's response time**.

If the server response is significantly delayed, it indicates successful command execution. This technique is useful for:

- Evaluating **`true`/`false`** conditions
- Extracting information bit-by-bit using conditional logic
- Bypassing output filtering or logging

##### Example Payload

```bash
; sleep 5
```

Although slower due to its indirect nature, this technique is effective in **highly restrictive environments** where output channels are blocked or sanitized.

#### 2.2 File-Based Technique (Semi-Blind)

In this approach, attackers **redirect command output** to a **file on the server**, which they can then access through the web application or other means. Output redirection is typically done using:

```bash
; whoami > /var/www/html/output.txt
```

If the file is served by the web server, the attacker can retrieve it with:

```
http://target/output.txt
```

This technique bridges the gap between blind and classic injections and is useful when:

- Output is suppressed in the HTTP response
- Filesystem write access is available
- Static file retrieval is possible

##### 2.2.1 Tempfile-Based Technique (Advanced Semi-Blind)

When the web root (e.g., `/var/www/`) is **not writable**, the attacker can use temporary directories like:

- `/tmp`
- `/var/tmp`

These directories are usually writable by the web server user (e.g., `www-data`), allowing attackers to store output there.

However, since these files may not be directly accessible via the web interface, the attacker can combine this method with a **time-based readout** to infer the contents.

##### Example Scenario

1. **Write output** to a random temp file:

```bash
; whoami > /tmp/X7s9o.txt
```

2. **Check file size** via a time-based condition:

```bash
; [ $(wc -c < /tmp/X7s9o.txt) -eq 5 ] && sleep 5
```

By adjusting the length comparison and measuring delays, attackers can extract the contents **character-by-character** or **bit-by-bit**, even when they cannot access the file directly.

---
