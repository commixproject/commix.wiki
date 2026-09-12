<p align="center">
  <img alt="CommixProject" src="https://commixproject.com/images/logo-header.png" height="120" />
</p>

<p align="center">
  <a href="https://github.com/commixproject/commix/actions/workflows/builds.yml"><img alt="Builds Tests" src="https://github.com/commixproject/commix/actions/workflows/builds.yml/badge.svg"></a>
  <a href="https://www.python.org/downloads/"><img alt="Python 3.7+" src="https://img.shields.io/badge/python-3.7+-yellow.svg"></a>
  <a href="https://github.com/commixproject/commix/blob/master/LICENSE.txt"><img alt="GPLv3 License" src="https://img.shields.io/badge/license-GPLv3-red.svg"></a>
  <a href="https://github.com/commixproject/commix/issues?q=is%3Aissue+is%3Aclosed"><img alt="GitHub closed issues" src="https://img.shields.io/github/issues-closed-raw/commixproject/commix.svg?colorB=ff0000"></a>
  <a href="https://x.com/commixproject"><img alt="X" src="https://img.shields.io/badge/x-@commixproject-blue.svg"></a>
</p>

**Commix** (short for [**comm**]and [**i**]njection e[**x**]ploiter) is an open source penetration
testing tool, written by [Anastasios Stasinopoulos](https://github.com/stasinopoulos)
([@ancst](https://x.com/ancst)), that automates the detection and exploitation of
[command injection](https://owasp.org/www-community/attacks/Command_Injection) vulnerabilities.

Command injection is easy to introduce and easy to miss: an application passes user input into a
shell, and a single unescaped separator turns a parameter into arbitrary code execution. What makes
it hard to test by hand is that the evidence is rarely in the response. The command may run and
print nothing, its output may be swallowed by the page, or the only thing that changes is how long
the reply takes. Commix exists to close that gap - it proves execution through whichever channel the
target actually leaves open, then gives you a shell through it.

This wiki is the user's manual: what commix supports, what every option does, and how to drive it
against real targets.

## Where to start

| If you want to | Read |
|---|---|
| Understand every option and switch, with examples | [[Usage]] |
| See how detection and exploitation actually work | [[Techniques]] |
| Follow worked examples against vulnerable applications | [[Usage examples]] |
| Get an interactive, reverse or bind shell | [[Getting shells]] |
| Evade input filters and WAFs | [[Filters bypass examples]] |
| Practise safely on deliberately vulnerable targets | [[Command injection testbeds]] |
| Extend commix with your own module | [[Module development]] |
| Install it or keep it current | [[Download and update]] |

## What commix does

* **Five injection techniques** - classic, dynamic code evaluation, time-based, file-based (with a
  tempfile-based variant for write-restricted targets), and out-of-band (OAST) over HTTP/S and DNS.
  Each one recovers command output through a different channel, so a target that defeats one is
  often still reachable by another.
* **A broad injection surface** - GET/POST parameters, HTTP headers, cookies, and JSON/XML request
  bodies, plus the `shellshock` module for CGI targets.
* **Shells, not just proof** - an `os_shell` on the target, built-in `reverse_tcp` and `bind_tcp`
  modes, and file `download`/`upload` over the established shell.
* **Enumeration and file access** - current user, hostname, privileges, system information, users
  and password hashes; reading from and writing to files on the target host.
* **Filter and WAF evasion** - Multiple combinable tamper scripts, applied in a deterministic order, chunked
  transfer encoding, and a set of them turned on by commix itself once protection is detected.
* **Flexible targeting** - a single URL, a crawl, HTML forms, a sitemap, a proxy log, a bulk file, a
  raw HTTP request file, or piped `stdin`; every request of a log or request file is tested, and
  `--scope` keeps the run to the targets that belong to the assessment.
* **Resumable scans** - results are stored per target in a session file, and can be exported to JSON,
  every injection point coming with a `curl` command that reproduces it.

Commix supports PHP, Python, Perl, Ruby and CGI back-ends, with experimental support for ASP.NET and
JSP, and works against both Unix-like and Windows targets - see
[Windows and Unix-like targets at a glance](Techniques#windows-and-unix-like-targets-at-a-glance)
for how the payloads differ.

> [!IMPORTANT]
> **This project is in active development.** Expect breaking changes between revisions. Review the
> [changelog](https://github.com/commixproject/commix/blob/master/doc/CHANGELOG.md) before updating.
>
> Commix is primarily built to be used as a standalone CLI tool, and it executes operating system
> commands on the targets it tests. **Running commix as a service may pose security risks.** It is
> recommended to use it with caution, and only against systems you own or have explicit
> authorisation to test.

## Links

* Source code: https://github.com/commixproject/commix
* Issues tracker: https://github.com/commixproject/commix/issues
* Project site: https://commixproject.com
