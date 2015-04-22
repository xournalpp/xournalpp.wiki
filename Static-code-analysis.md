# Xournal++ static code analyis

On this wiki you can find description and manual to run static code analysis of the Xournal++ project.

Tools which may be used:

## Cppcheck
TODO

## clang
To run a scan execute in the root folder:
`scan-build-3.5 make`

After the analysis is finished you can look at the results with this command:
`scan-view-3.5 /tmp/scan-build-XXXXXXXXXXXX` (replace path)

