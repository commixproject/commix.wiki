# Download and Update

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

### Verify installation

To verify that commix is installed and accessible, run:

```bash
$ python commix.py --version
```

This will print the current version of commix and confirm that it is working correctly.
