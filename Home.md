# welcome to slipknot!

## overview

Slipknot is a very basic script that allows for command line aliasing. The codebase is currently less than 100 lines of Python. It functions very similarly to a POSIX system's `~/.bashrc` file, and for the moment there's not a huge difference, but it has some cool stuff IMHO. More will be added with future releases. I'll fork this at some point and post a Windows version.

## dependencies

Slipknot depends on the following software:

- `python2.7`, with the standard libraries `os` and `subprocess`.
- `xfce4-terminal`, the standard terminal emulator for XFCE.
- `nano`
- `gedit`

## installing

1. Make sure that you have all of the dependencies met.
2. Clone this repo into some otherwise empty directory.
3. Edit your /etc/environment file, or the equivalent file in your distro. Add an environment variable called SLIPKNOT_HOME, and copy the location of the Slipknot folder that git cloned this repo into.
4. Add the location of the launcher to the executable path.
5. Restart your computer.
6. Enjoy!

## using

The databases in this program are very simple- they're just lists of equivalence statements, of the form `ff = firefox`. In this example, `ff`, the key, is what you type so that Slipknot executes `firefox`, the value.

That's pretty much the basics right there. The databases can be as simple or as complex as you want.

Beginning with v1.9, you can set shortcuts to other databases. To do this, add a new equivalence that points to a file ending in `.db`. Then, when you type in the key of the database, it will switch into that database (assuming it exists).

The following commands are built in:

- `x`,`exit`,`close`: These are fairly self-explanatory. They all do the same thing: they close the program.
- `c`,`clear`: This is a Slipknot reset. It was originally meant to function like the `bash` command `clear`, but it came out a little differently than I meant.
- `d`,`def`,`default`: This boots you back to the default database, what ever that is, assuming you changed the current database.
- `help`: Opens the current database in `nano` so you can find the command you are looking for. A more elegant solution is in the works.
- `edit-db`: Edits the current database in Gedit.

## when things go south

If something breaks, **let me know**. File a bug report or tweet me about it or something. Reporting a bug is a huge favor to me.

I am aware of the bug that prevents `cd` from working. I have a fix in the works, but it's not here yet. My apologies.

## reserved words

The following words are reserved:

- `x`
- `exit`
- `close`
- `clear`
- `default`
- `def`
- `d`
- `help`
- `edit-db`

You can make entries in databases that have these names, they just won't ever do anything.