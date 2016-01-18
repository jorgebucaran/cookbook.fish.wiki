> [[Home]] ▸ Intro ▸ **Start**

## Contents
1. [The Terminal Window](#the-terminal-window)
2. [The Shell](#the-shell)
3. [Shell Modes](#shell-modes)
4. [Further Reading](#further-reading)


### The Terminal Window

The terminal is a dark and lugubrious place. This is not because of its mysterious ways, but because developers gravitate toward darker window backgrounds. Here is mine at the time of this writing.

![](https://cloud.githubusercontent.com/assets/8317250/12378535/cbfdd074-bd83-11e5-8c55-419fdbf97798.gif)

You can configure your terminal program to show you a different background color if you like. On OS X, access your terminal settings by pressing <kbd>⌘</kbd> + <kbd>,</kbd> select the Profiles tab and modify the Background under _Colors & Effects_. On Linux, if you are using the Gnome Desktop Environment, you can press <kbd>Ctrl</kbd> + <kbd>E</kbd> + <kbd>O</kbd> to access your terminal profile settings directly. 

Briefly introduced in the last section, a terminal is short for terminal emulator in UNIX-speak. A terminal emulator typically has a graphical user interface and can manage multiple shell _sessions_ simultaneously, making it simple to switch between the shell and other running applications. The terminal emulator is also responsible for translating user input into _control sequences_ the shell can process.

<kbd>←</kbd> → `\e[D` → _backward-char_ → move cursor to the left

<sub>[Example](http://unix.stackexchange.com/a/4132/90327) by Gilles from [Unix & Linux Stack Exchange](http://unix.stackexchange.com/)</sub>

### The Shell

The shell is a program used to manipulate files and run other programs in UNIX. The shell communicates with a terminal, for example, a remote server around the world or a virtual terminal like `/dev/tty`, which is how the operating system represents _your_ terminal. 

When you open your terminal window, this is the terminal you see and interact with. Purists may find this definition imperfect, but it works for the most part.

Several shell programs exist. The default shell on Linux and OS X is [Bash][bash], which stands for Bourne-again shell, and it was introduced in 1989 by Brian Fox as [GNU][gnu]'s free-software alternative to Stephen R. Bourne's long-time de facto, one and only [_sh_][sh].

Other well-known shells, are [ash][ash], [csh][csh], [ksh], the very popular [zsh][zsh] and the leading star of this document, [Fish][fish], the friendly interactive shell. 


### Shell Modes

Shells can start in different modes. 

+ **Interactive**, basically a read-eval-print loop or [REPL][repl], is the shell mode where you can enter commands and the shell will read them each at a time producing some output possibly. When you create a new terminal window, what you see is an _interactive_, _non-login_ shell. Non-login because you are _already_ logged into your system.

![](https://cloud.githubusercontent.com/assets/8317250/12393121/fbe8a788-be36-11e5-84c6-e213ce899238.gif)

**Non-interactive**, usually a _sub shell_ run from within another shell or automated process. That shell is normally a non-login shell, because the calling user has already logged in. A shell running a script is always a non-interactive shell, but the script can emulate an interactive shell by prompting the user to input values.

<sub>[Definition](http://unix.stackexchange.com/a/170499/90327) by chaos from [Unix & Linux Stack Exchange](http://unix.stackexchange.com/)</sub>


![](https://cloud.githubusercontent.com/assets/8317250/12393073/baa95448-be36-11e5-8cd4-dad92c9d30e9.gif)

**Login**, like the name suggests, this shell requires a username and password. When you first log into your system and type your username and password, this creates a _login_, _non-interactive_ shell that starts the desktop environment. When you `ssh` to a server, this starts a _login_, _interactive_ shell. In the following example, I start a new interactive, login shell by authenticating my username with [`su`][su].

![jan 18 2016 23 02](https://cloud.githubusercontent.com/assets/8317250/12393200/95ce7d3c-be37-11e5-8295-8d09ab9f501b.gif)

**Non-login**, is the most commonly used shell once you have logged into your system. Both interactive or non-interactive shells are also often non-login. Excluding the Login shell example above, all other examples seen so far are non-login shells.

In the [next]() section, you will learn how to download and switch your default shell to Fish.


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

[repl]: https://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop

[su]: http://man7.org/linux/man-pages/man1/su.1.html

[1]: http://askubuntu.com/questions/14284/why-is-a-virtual-terminal-virtual-and-what-why-where-is-the-real-terminal
[2]: http://unix.stackexchange.com/questions/4126/what-is-the-exact-difference-between-a-terminal-a-shell-a-tty-and-a-con
[3]: http://lwn.net/Articles/136232/