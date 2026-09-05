A few runs against the [commix testbed](Command-injection-testbeds), showing what commix prints while
it works. All of them target the same POST parameter, so the differences between them are the
options in use rather than the target.

Verbose output (option `-v` set to `1`):

At the default verbosity commix reports only what it concluded. Level `1` adds every payload it
sends and the `debug` lines behind each decision, which is the quickest way to see *why* a target was
classified the way it was. Here the heuristic test flags the POST parameter `addr` as likely
injectable on a Unix-like shell, and the run then confirms three separate techniques against it -
classic, time-based and file-based - each with its own payload shape. The file-based test is the one
that asks questions: it needs a writable directory and a URL under which the file it writes can be
read back. Note the `debug` line skipping the out-of-band test, which only runs when `--oob` is
given. The run ends in `os_shell`, where `uname -a` returns the target's real kernel string.

<img alt="v1" src="https://github.com/user-attachments/assets/cdb3335d-df06-48ef-a388-1d18c823fd8e" />

Concatenation of two (2) tamper scripts to obfuscate the injected payloads (option `--tamper` set to `space2ifs,uninitializedvariable`):

Tamper scripts rewrite the payload without changing what it does, so it survives filters that match
on its literal text. The two here compose: `space2ifs` replaces every space with `${IFS}`, the
shell's own field separator, and `uninitializedvariable` sprinkles `${NU}` - a variable that was
never set, and therefore expands to nothing - between the characters of each command. The result is
a payload with no spaces and no recognisable command words left in it, as the `payload` lines show.
Detection is unaffected: the same three techniques are confirmed, and `uname` still answers from
`os_shell`.

<img alt="tampers" src="https://github.com/user-attachments/assets/99d646cd-f561-4e9e-8b15-006c47073179" />

Wizard mode (switch `--wizard`):

The wizard asks for the few things a scan cannot start without - target URL, POST data, and how hard
to look - and then runs with sensible defaults, so a first assessment needs no knowledge of the
option set. It is also the clearest look at commix's default verbosity: no payloads, just the
progress of each technique and the injection points that came out of it.

<img alt="wizard" src="https://github.com/user-attachments/assets/9df7d424-c717-4aa9-82d8-727753a24eec" />

Reverse Shell:

From `os_shell` you can switch to `reverse_tcp` and turn a confirmed injection point into a proper
interactive session. `use reverse_tcp` lists the compatible payloads - netcat variants, PHP, Perl,
Ruby, Python, socat, bash, ncat, Meterpreter and the web delivery ones - and the mode then follows a
`set payload` -> `set` -> `run` flow, with `LHOST` and `LPORT` naming where the target should call
back to. Answering yes to the built-in handler means commix catches the connection itself, so no
separate `nc -lvp` listener is needed. The session opens, and `uname -a` now runs on the target
through the reverse shell rather than through an injected HTTP request.

<img alt="rev_shell" src="https://github.com/user-attachments/assets/ddeceff2-409a-43ee-9c4f-c433fa36b4d4" />
