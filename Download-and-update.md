Commix is a cross-platform command-line tool that can be easily downloaded and updated using `Git`, or by retrieving the latest packaged archive from the official repository.

### Clone the Official Repository (Recommended)

To get the latest development version of commix, clone the GitHub repository:

```bash
$ git clone https://github.com/commixproject/commix.git commix
```

This method is recommended as it allows for easy updates with a single command.

### Download a release archive

If you prefer not to use `Git`, you can manually download the latest source code archive:

- [Download ZIP](https://github.com/commixproject/commix/zipball/master)
- [Download TAR.GZ](https://github.com/commixproject/commix/tarball/master)

After downloading, extract the archive and navigate into the extracted directory to begin using commix.

### Keeping commix updated

If you cloned the repository **using `Git`**, you can update commix at any time by running:

```bash
$ python commix.py --update
```

This fetches the latest revision from the official repository and moves the clone forward to it.

> [!NOTE]
> - The update is applied to the directory commix is installed in, whichever directory you happen to
>   run it from.
> - Local changes are never discarded. If any file git tracks differs from the installed revision
>   (edited, staged, deleted or renamed), the update is not applied and commix names the files:
>   commit or stash them first. Files git does not track are left untouched; an update that would
>   overwrite one of them is not applied either.
> - Only a fast-forward is applied. A clone with commits of its own that the official repository
>   does not have is not updated, and commix says how many there are.
> - Where the update cannot be completed - no `git` on the system, no network, an interrupted
>   download - commix says why and that nothing was changed, and exits with a non-zero status. An
>   update that stopped part-way names the previous revision and the `git reset --keep` command
>   that returns to it.
> - The result is checked against the revision the clone now holds, and the version it reports is
>   read back from the updated files.
> - A copy that is not a git clone, such as an extracted archive, is not changed: `--update` says
>   whether a newer version exists and where to download it.
> - At the start of a run, a clone older than the official version is told so; nothing is applied
>   until `--update` is asked for. `--offline` skips this check. The check goes through `--proxy`
>   or Tor as the run's own requests do, with the `--proxy-cred` credentials.
> - A copy that has gone more than 180 days without one says so at the end of a run, naming how long
>   it has been. It is read off the files on disk rather than asked of anything, so a run that never
>   reaches the network still knows.

### Verify installation

To verify that commix is installed and accessible, run:

```bash
$ python commix.py --version
```

This will print the current version of commix and confirm that it is working correctly.
