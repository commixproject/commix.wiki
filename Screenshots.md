A few runs against the [commix testbed](Command-injection-testbeds), showing what commix prints while
it works. Unless noted otherwise they target the same POST parameter, so the differences between them
are the options in use rather than the target.

## Verbose output

`-v 1`

At the default verbosity commix reports only what it concluded. Level `1` adds every payload it
sends and the `debug` lines behind each decision, which is the quickest way to see *why* a target was
classified the way it was. Here the heuristic test flags the POST parameter `addr` as likely
injectable through a POSIX shell, and the run then confirms three separate techniques against it -
results-based, time-based and file-based - each with its own payload shape. The file-based test is the one
that asks questions: it needs a writable directory and a URL under which the file it writes can be
read back. Note the `debug` line skipping the out-of-band test, which only runs when `--oob` is
given. The run ends in `os_shell`, where `uname -a` returns the target's real kernel string.

<img alt="v1" src="https://github.com/user-attachments/assets/cdb3335d-df06-48ef-a388-1d18c823fd8e" />

## Tamper script chaining

`--tamper="space2ifs,uninitializedvariable"`

Tamper scripts rewrite the payload without changing what it does, so it survives filters that match
on its literal text. The two here compose: `space2ifs` replaces every space with `${IFS}`, the
shell's own field separator, and `uninitializedvariable` sprinkles `${NU}` - a variable that was
never set, and therefore expands to nothing - between the characters of each command. The result is
a payload with no spaces and no recognisable command words left in it, as the `payload` lines show.
Detection is unaffected: the same three techniques are confirmed, and `uname` still answers from
`os_shell`.

<img alt="tampers" src="https://github.com/user-attachments/assets/99d646cd-f561-4e9e-8b15-006c47073179" />

## Wizard mode

`--wizard`

The wizard asks for the few things a scan cannot start without - target URL, POST data, and how hard
to look - and then runs with sensible defaults, so a first assessment needs no knowledge of the
option set. It is also the clearest look at commix's default verbosity: no payloads, just the
progress of each technique and the injection points that came out of it.

<img alt="wizard" src="https://github.com/user-attachments/assets/9df7d424-c717-4aa9-82d8-727753a24eec" />

## Out-of-band over HTTP(S)

`--oob`

This run targets `blind.php`, which returns nothing useful about the command it ran, so there is no
output to read and nothing to time. The out-of-band channel sidesteps that entirely: commix registers
a unique subdomain on an [interactsh](https://github.com/projectdiscovery/interactsh) server and asks
the target to reach it. If the request arrives, the command ran - the proof comes from a third party
rather than from the response.

By default the public `oast.fun` server is used, and the `info` line says so along with
`--oob-server`, which points the run at a self-hosted one instead. The payload is a single
`wget -qO-` to the registered subdomain, with a marker (`IGOWPP`) and an arithmetic expression the
shell has to evaluate, so a callback proves execution rather than mere reachability. Twelve requests
in, the technique is reported as **Out-of-band (HTTPS)** and `os_shell` opens on a target that never
echoed a byte back.

<img alt="oob_https" src="https://github.com/user-attachments/assets/f4cdbcc1-6d83-41ca-a952-f0c28837e1aa" />

## Out-of-band over DNS

`--oob --oob-transport=dns`

Egress filtering usually stops outbound HTTP long before it stops DNS resolution, so when the HTTP(S)
channel is blocked, `--oob-transport` changes what the target is asked to speak. The same interactsh
subdomain is used; only the client changes.

The payload is the interesting part. Rather than assuming a particular resolver is installed, it
names four of them - `nslookup`, `getent hosts`, `host` and `ping -c1` - chained on the separator
being tested, so whichever is present does the work and the payload still carries the one operator
it is there to prove. A lookup of
the subdomain is enough: commix sees the query arrive at the server and confirms the injection
without a single byte of command output. Eleven requests, reported as **Out-of-band (DNS)**, and
`uname -a` then answers through `os_shell` as usual.

<img alt="oob_dns" src="https://github.com/user-attachments/assets/7f7c4502-eca4-4cd9-bddd-1353e9a406f4" />

## Reverse shell

`os_shell` -> `use reverse_tcp`

From `os_shell` you can switch to `reverse_tcp` and turn a confirmed injection point into a proper
interactive session. `use reverse_tcp` lists the compatible payloads - netcat variants, PHP, Perl,
Ruby, Python, socat, bash, ncat, Meterpreter and the web delivery ones - and the mode then follows a
`set payload` -> `set` -> `run` flow, with `LHOST` and `LPORT` naming where the target should call
back to. Answering yes to the built-in handler means commix catches the connection itself, so no
separate `nc -lvp` listener is needed. The session opens, and `uname -a` now runs on the target
through the reverse shell rather than through an injected HTTP request.

<img alt="rev_shell" src="https://github.com/user-attachments/assets/ddeceff2-409a-43ee-9c4f-c433fa36b4d4" />
