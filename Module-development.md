Commix supports a modular design, making it easy to extend its capabilities by adding custom Python modules. This is useful for penetration testers, researchers, and developers who want to cover a vulnerability class that the standard techniques do not reach, without touching the core engine.

## Modules versus techniques

A **technique** is one of the ways commix proves and drives command execution through an injectable
parameter - results-based, dynamic code evaluation, boolean-based, time-based, file-based, tempfile-based. They are
selected with `--technique`/`--skip-technique`, or by the injection type they report with `--type`,
and are tested against every injection point commix finds.

A **module** is a self-contained check for a vulnerability class that does not fit that model,
usually because the injection point is not a parameter at all. It is named with `--module`, runs
instead of the normal detection flow, and never goes through `--technique`. The bundled
`shellshock` module is the reference implementation: it injects through HTTP headers, not
parameters.

Out-of-band is deliberately *not* one of the `--technique` letters for this reason - it is the
`--oob` switch, so that it can serve the modules too. A module can therefore offer OAST detection
and command execution of its own; `shellshock.py` does exactly that.

---

## Creating a new module

Assume we want to add a module named `new_module`, which a run asks for with `--module="new_module"`. A module has no option of its own: `--module` is the only one, and it takes the name the registry files the module under.

### Step 1: Create the module package

Each module is its own package under `src/core/modules/`:

```
src/core/modules/new_module/
├── __init__.py
└── new_module.py
```

The `__init__.py` may be empty. Placing a bare `.py` file directly in `src/core/modules/` is not
enough - the loader imports a module path, so the package must exist.

### Step 2: Define the handler

The entry point is a **handler function**, not `main()`. Its signature is fixed:

```python
def new_module_handler(url, http_request_method, filename):
    # url                 : the target URL currently being tested
    # http_request_method : the HTTP method in use (e.g. 'GET', 'POST')
    # filename            : the session/output file, passed to the shared checks helpers
    ...
```

The handler is responsible for the whole lifecycle of its check: detection, reporting the injection
point, and post-exploitation. When it is done it should end the run the same way the core engine
does, rather than returning into the normal detection flow.

### Step 3: Register the module

Open `src/utils/settings.py` and add an entry to the `MODULES` registry. The key is the name
`--module` takes, and the value is the import path paired with the handler's name:

```python
MODULES = {
  "shellshock": ("src.core.modules.shellshock.shellshock", "shellshock_handler"),
  "new_module": ("src.core.modules.new_module.new_module", "new_module_handler"),
}
```

`load_modules()` walks this registry and runs the first module `--module` named, so no import or
call has to be hand-written into the loader. The registry lives in `settings.py` so that the option
parser can read it without importing the loader.

That is the only registration step: `--module` accepts any key in the registry, marks the matching
module to be run, and reports a name that matches nothing before the target is contacted. Nothing
has to be added to `cmdline.py`.

---

## Reusing the core building blocks

A module should reuse the shared core building blocks instead of reimplementing them. Rolling your
own request or output-recovery logic means losing session resume, tamper scripts, WAF handling and
the `--os-shell` modes for free. The pieces most modules need:

| What you need | Use |
|---|---|
| Sending requests | `src.core.requests.requests` |
| Detection helpers, payload tails, OOB proof checks | `src.core.controller.checks` |
| `--file-read`/`--file-write` support | `checks.run_file_access(execute_cmd, filename)` |
| Offering the interactive shell | `checks.suggest_os_shell()` |
| The `os_shell`/`reverse_tcp`/`bind_tcp` modes | `src.core.controller.shell_options` |
| Storing and resuming injection points | `src.utils.session_handler` |
| Ending the run cleanly | `checks.quit(filename, url, hard_exit=False)` |

Most of these are reached through a single callback your module provides - a
`execute_cmd(cmd) -> output` function that runs one command on the target and returns its output.
Once that exists, the shared helpers handle enumeration, file access and the shell modes without
the module knowing how any of them work.

---

## Summary

To add a new module to commix:

1. Create `src/core/modules/<name>/` with an `__init__.py` and `<name>.py`.
2. Define `<name>_handler(url, http_request_method, filename)` as the entry point.
3. Register it in the `MODULES` dict in `src/utils/settings.py`, as the import path paired with the
   handler's name.
4. Reuse the shared helpers rather than reimplementing requests, file access or the shell modes.

Nothing is added to `src/core/parse/cmdline.py`: `--module` takes any key in the registry.

Read [`shellshock.py`](https://github.com/commixproject/commix/blob/master/src/core/modules/shellshock/shellshock.py)
as the worked reference - it covers header-based injection, session resume, OAST detection and
command execution, file access and post-exploitation in the shape described above.

## Example use cases for custom modules

- Vulnerability classes injecting through something other than a parameter (headers, cookies, protocol fields)
- Target-specific fingerprinting before the standard techniques run
- CVE-specific checks with their own payload set
- Integration with external tools or platforms
- Automated post-exploitation routines

By leveraging this extensibility, users can adapt commix to fit specialized workflows or research
requirements.
