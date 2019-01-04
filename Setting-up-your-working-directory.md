Before you start modifying the game, you will need to set up your working directory, as well as have the appropriate tools.
1. Download all the necessary tools:
    * An unmodified iso for the game, CRC32 hash `64A5777F`
    * Atlas 1.11
    * crifilesystem (should contain CpkFileBuilder.exe)
    * UMDgen
2. Clone the repository to your local machine. The directory you clone it to is probably called `steins-gate-hrdarling-patch`. I will call this the *working directory* from now on.
3. Put Atlas.exe in the working directory
4. Make a folder in the working directory called `crifilesystem` and put all of the crifilesystem files there
5. Make two empty folders in the working directory: `original-data` and `patch-data-merged`
6. Compile topographer by running `make all` in the command line in the working directory
    * **If you're on Windows and using MinGW:** Use msys as your command line! The makefile is written for a bash-like system, so just using Powershell or CMD will not work.

Once that is complete, your working directory is set up.