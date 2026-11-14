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

This will pull and apply the latest updates directly from the official repository.

> [!NOTE]
> - The update is applied to the directory commix is installed in, whichever directory you happen to
>   run it from.
> - Files that git tracks are restored to the repository's own copies before pulling, so local edits
>   to commix's own source are lost. Anything else you keep in that directory is left untouched.
> - Where the update cannot be completed - no `git` on the system, no network, or a repository that
>   has diverged from the official one - commix says why rather than reporting success.
> - A copy that has gone more than 180 days without one says so at the end of a run, naming how long
>   it has been. It is read off the files on disk rather than asked of anything, so a run that never
>   reaches the network still knows.

### Verify installation

To verify that commix is installed and accessible, run:

```bash
$ python commix.py --version
```

This will print the current version of commix and confirm that it is working correctly.
