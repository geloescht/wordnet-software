WordNet 3.0 software distribution
=================================

This is a redistribution of the latest version of Princeton Univerity's software
for the WordNet project. The original README is preserved in README (without .md).
The purpose of this repository is to make WordNet buildable for modern and embedded
systems. For that purpose, the build dependencies on TCL/Tk have been removed, even
though the corresponding source files are preserved - only the library and the CLI
program `wn` will therfore be built by default.

The WordNet database that came with WordNet 3.0 is not included in this distribution.
You can download the original 3.1 database from https://wordnet.princeton.edu/download
or a regularly updated database from https://en-word.net/ (distributed under its own
license).
