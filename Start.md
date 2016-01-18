> [[Home]] ▸ **Intro**

## Contents
1. [The Terminal Window](#the-terminal-window)
2. [The Shell](#the-shell)
3. [Login/Non-Login + Interactive/Non-Interactive Shells][_
4. [Read, eval, print and loop](#read-eval-print-and-loop)
5. [Further Reading](#further-reading)


### The Terminal Window

The terminal is a dark and lugubrious place. This is not because of its mysterious ways, but because developers gravitate toward darker window backgrounds. Here is mine at the time of this writing.

![1](https://cloud.githubusercontent.com/assets/8317250/12378535/cbfdd074-bd83-11e5-8c55-419fdbf97798.gif)

You can configure your terminal program to show you a different background color if you like. On OS X, access your terminal settings by pressing <kbd>⌘</kbd>+<kbd>,</kbd> select the Profiles tab and modify the Background under _Colors & Effects_. On Linux, if you are using the Gnome Desktop Environment, you can press <kbd>Ctrl</kbd>+<kbd>E</kbd>+<kbd>O</kbd> to access your terminal profile settings directly. 

Briefly introduced in the last section, a terminal is short for terminal emulator in UNIX-speak. A terminal emulator typically has a graphical user interface and can manage multiple shell _sessions_ simultaneously, making it simple to switch between the shell and other running applications. The terminal emulator is also responsible for translating user input into _control sequences_ the shell can process.

<kbd>←</kbd> → `\e[D` → _backward-char_ → move cursor to the left

<sub>[Example](http://unix.stackexchange.com/a/4132/90327) by Gilles from [Unix & Linux Stack Exchange](http://unix.stackexchange.com/)</sub>

### The Shell

The shell is a program used to manipulate files and run other programs in UNIX. The shell communicates with a terminal, for example, a remote server around the world or a virtual terminal like `/dev/tty`, which is how the operating system represents _your_ terminal. 

When you open your terminal window, this is the terminal you see and interact with. Purists may find this definition imperfect, but it works for the most part.

Several shell programs exist. The default shell on Linux and OS X is [Bash][bash], which stands for Bourne-again shell, and it was introduced in 1989 by Brian Fox as [GNU][gnu]'s free-software alternative to Stephen R. Bourne's long-time de facto, one and only [_sh_][sh].

Other well-known shells, are [ash][ash], [csh][csh], [ksh], the very popular [zsh][zsh] and the leading star of this document, [Fish][fish], the friendly interactive shell. 

### Login/Non-Login + Interactive/Non-Interactive Shells


### Read, eval, print, and loop

Your terminal is a complex piece of software, but at its core is a 


### Further Reading

+ [Why is a virtual terminal “virtual”, and what/why/where is the “real” terminal?][1]
+ [What is the exact difference between a 'terminal', a 'shell', a 'tty' and a 'console'?][2]
+ [Original article by Axel Liljencrantz, introducing the Fish shell in 2005][3]


[terminal]: https://en.wikipedia.org/wiki/Computer_terminal

[gnu]: https://www.gnu.org/home.en.html

[bash]: https://en.wikipedia.org/wiki/Bash_(Unix_shell)
[sh]: https://en.wikipedia.org/wiki/Bourne_shell
[csh]: https://en.wikipedia.org/wiki/C_shell
[ksh]: http://www.kornshell.com/
[zsh]: https://en.wikipedia.org/wiki/Z_shell
[ash]: https://en.wikipedia.org/wiki/Almquist_shell

[fish]: https://en.wikipedia.org/wiki/Friendly_interactive_shell

[oh]: https://github.com/michaelmacinnis/oh
[elvish]: https://github.com/elves/elvish


[1]: http://askubuntu.com/questions/14284/why-is-a-virtual-terminal-virtual-and-what-why-where-is-the-real-terminal
[2]: http://unix.stackexchange.com/questions/4126/what-is-the-exact-difference-between-a-terminal-a-shell-a-tty-and-a-con
[3]: http://lwn.net/Articles/136232/