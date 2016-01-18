> [[Home]] ▸ **Intro**

## Contents
1. [The Terminal Window](#the-terminal-window)
2. [The Shell](#the-shell)
3. [Read, eval, print and loop](#read-eval-print-and-loop)
4. ...
5. [Further Reading](#further-reading)


### The Terminal Window

The terminal is a dark and lugubrious place. This is not because of its mysterious ways, but because developers gravitate toward darker window backgrounds. Here is mine at the time of this writing.

![1](https://cloud.githubusercontent.com/assets/8317250/12378535/cbfdd074-bd83-11e5-8c55-419fdbf97798.gif)

You can configure your terminal program to show you a different background color if you like. On OS X, access your terminal settings by pressing <kbd>⌘</kbd>+<kbd>,</kbd> select the Profiles tab and modify the Background under _Colors & Effects_. On Linux, if you are using the Gnome Desktop Environment, you can press <kbd>Ctrl</kbd>+<kbd>E</kbd>+<kbd>O</kbd> to access your terminal profile settings directly. 

Briefly introduced in the last section, a terminal is short for terminal emulator. A terminal emulator typically has a graphical user interface and lets you manage multiple shell _sessions_ as separate windows, making it simple to switch between other applications. The terminal emulator is also responsible for translating user input into _control sequences_ the shell is able process. When the shell receives these can convert these sequences into commands. 

&nbsp;&nbsp;<kbd>Left</kbd> → `\e[D` → backward-char / move left

<sub>[Example](http://unix.stackexchange.com/a/4132/90327) by Gilles from [Unix & Linux Stack Exchange](http://unix.stackexchange.com/)</sub>

### The Shell

The shell is a program that can communicate with terminal independently from the terminal window. The shell is used to manipulate files and run other programs in the operating system. We will come back to this definition later, when we learn that _everything_ is a file in UNIX.

It is often used interactively, via a terminal. Several Shell programs exist, Bash being arguably the most common used shell today. Other shells, in no particular order, includes Bourne Shell, C-shell, Dash, Tsch, Ksh, and the increasingly popular zsh. There are many more.

The shell provides you with an interface to the UNIX system. It gathers input from you and executes programs based on that input. When a program finishes executing, it displays that program's output.


A shell is the primary interface that users see when they log in, whose primary purpose is to start other programs. (I don't know whether the original metaphor is that the shell is the home environment for the user, or that the shell is what other programs are running in.)



### Read, eval, print, and loop

Your terminal is a complex piece of software, but at its core is a 


### Further Reading

+ [Why is a virtual terminal “virtual”, and what/why/where is the “real” terminal?][1]
+ [What is the exact difference between a 'terminal', a 'shell', a 'tty' and a 'console'?][2]



[terminal]: https://en.wikipedia.org/wiki/Computer_terminal

[1]: http://askubuntu.com/questions/14284/why-is-a-virtual-terminal-virtual-and-what-why-where-is-the-real-terminal
[2]: http://unix.stackexchange.com/questions/4126/what-is-the-exact-difference-between-a-terminal-a-shell-a-tty-and-a-con