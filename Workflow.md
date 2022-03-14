## Creating a script
Script files in PowerBeep don't have any particular extensions, so you can create a file with any extension, and write your script.

For this example I named my file ``beeper.bp``, and I'll open it up in VSCode.

![](https://user-images.githubusercontent.com/85254326/158228439-dba8bede-0ce6-4fe3-b646-d083402b4afe.png)


## Syntax
The syntax in PowerBeep is simple. You can chose 1 out of 2 keywords per line, followed by an optional integer value, that defaults to 1 if missing.
The keywowds (case-insensitive) in PowerBeep are:
* ``BEEP`` - Emits a beep sound the amount of times specified.
* ``WAIT`` - Delays the execution of the program by the amount of time (in milliseconds) specified.