## Creating a script
Script files in PowerBeep don't have any particular extensions, so you can create a file with any extension, and write your script.

For this example I named my file ``beeper.bp``, and I'll open it up in VSCode.

![](https://user-images.githubusercontent.com/85254326/158228439-dba8bede-0ce6-4fe3-b646-d083402b4afe.png)


## Syntax
The syntax in PowerBeep is simple. You can chose 1 out of 2 keywords per line, followed by an optional integer value, that defaults to 1 if missing.
The keywowds (case-insensitive) in PowerBeep are:
* ``BEEP`` - Emits a beep sound the amount of times specified.
* ``WAIT`` - Delays the execution of the program by the amount of time (in milliseconds) specified.

## Compiling
After you're done building your program, you'd likely want to compile it.

PowerBeep's dev kit has got you covered.

### First of all, you need to compile your program.

You can use the resource builder utility to generate the application data and compile your code.

First of all, introduce the script file path.

![](https://user-images.githubusercontent.com/85254326/158235648-3772d196-31b6-462a-8e62-dda73a9603ec.png)

Then, introduce the name of your application.

![](https://user-images.githubusercontent.com/85254326/158235859-7acd6697-628a-4095-a7e2-f51d9fb53f6a.png)

Finally, introduce the output path.

In the end you should have 2 files.

![](https://user-images.githubusercontent.com/85254326/158236246-1744ddf9-5a0d-403a-ad11-d19477707cb5.png)

### Second of all, you need to create the runtime.
Copy the core runtime to your desired location.
Your folder should look like this:

![](https://user-images.githubusercontent.com/85254326/158236709-aaa0c987-db1b-4aeb-ab1b-783d307b3506.png)

Next, copy the compiled files to the runtime's data folder.

![](https://user-images.githubusercontent.com/85254326/158236948-62872c74-2d86-44d4-90c7-a3c2ac77cf2e.png)

Additionally, rename the exe to your desired name.

Now, it's time to enjoy the sweet beep.

