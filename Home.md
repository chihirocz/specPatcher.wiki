Welcome to the specPatcher wiki!

## Description
_specPatcher_ is a very simple bash script used as a tool for handling RPM packages.

The script takes all patches described in RPM's spec file and applies them to unzipped tarball (source) directory.
After each applied patch, the script commits the changes to git repository.

## Purpose
With this solution, the RPM package maintainer can instantly work with latest image of the package in order to create another patch above all changes.
The work with separated commits helps to track changes and reuse the source for another future patches.

## Known limitations
So far the script relies on preparations made by user:
* The source tarball must be extracted to separated directory.
* Git repo must be initialized manually within the extracted directory.
* The script needs two arguments: the path to directory with specfile and the specfile filename.