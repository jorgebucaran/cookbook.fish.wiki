

> [[Home]] ▸ Start ▸ **Requirements**

## Contents
1. [What do you need?](#what-do-you-need)
2. [What is a terminal emulator?](#what-is-a-terminal-emulator)
3. [Further Reading](#further-reading)


This manuscript targets absolute shell beginners, but there are a few things the author has taken for granted. If you are unsure about your environment setup or would like to review a bit about terminal miscellanea, keep reading.

### What do you need?

You need a UNIX-like operating system, for example, [Linux][get-linux] or [OS X][get-osx].

If you are on Windows, you need to [run](http://www.howtogeek.com/170870/5-ways-to-run-linux-software-on-windows/) a Virtual Machine or have the ability to use a UNIX shell. Using a UNIX shell natively on Windows is beyond the scope of this document, but you can try [this search][search]. Good luck!

The last thing you need is a [terminal emulator][term-emulator]. If you are using a UNIX-like system, you already have one.

For example, OS X ships with [Terminal.app][term.app] by default, but there are [other](https://en.wikipedia.org/wiki/List_of_terminal_emulators#Mac_OS_X) options if you are so inclined.

![](https://cloud.githubusercontent.com/assets/8317250/12356378/bc2f8d08-bbe5-11e5-8e4f-e52280d53c69.png)

If you are on Linux, your default terminal program depends on your distribution and desktop environment, but chances are it looks almost the same as the one in the picture above.

I am on OS X, but I use [iTerm 2][iterm] because it has great support for Powerline [patched fonts][fonts] and I enjoy customizing my prompt.

![jan 18 2016 23 40](https://cloud.githubusercontent.com/assets/8317250/12394048/d4246ac4-be3c-11e5-90eb-49199c9bf716.gif)

Are we done yet? Almost. Keep reading to find out what a terminal _emulator_ is anyway.


### What is a terminal emulator?

Similar to how emulators for Atari® or GameBoy® emulate a game console, a [terminal emulator][term-emulator] emulates a _[terminal][term]_. You rarely see one these days, but here is one.

![dec_vt100_terminal](https://cloud.githubusercontent.com/assets/8317250/12354963/e181ddda-bbdc-11e5-953d-9ea766960035.jpg)

<sub>[Photo](https://en.wikipedia.org/wiki/VT100#/media/File:DEC_VT100_terminal.jpg) by Morn. [CC BY 2.0][cc-by]</sub>

Look familiar? Based in even older devices known as a [teletypes][tty], these computer-like relicts, were single-function, crude and quickly became obsolete, but the systems they were used to interact with, [mainframes][mf], did not. Therefore, terminals had to be emulated to continue communicating with mainframes using modern computers and as a result, we are still using them today.

Congratulations! You have reached the end of the setup.


### Further Reading

+ [UNIX Operating System][1]
+ [Teleprinters][2]


<p align=right>
<strong><sub><a href="#">TOP</a></sub></strong>
</p>

[1]: https://simple.wikipedia.org/wiki/UNIX
[2]: https://en.wikipedia.org/wiki/Teleprinter


[get-linux]: http://lifehacker.com/5778882/getting-started-with-linux-the-complete-guide
[get-osx]: http://www.apple.com/osx/
[term.app]: https://en.wikipedia.org/wiki/Terminal_(OS_X)
[iterm]: https://github.com/gnachman/iTerm2
[search]: https://duckduckgo.com/?q=running+a+unix+shell+on+windows
[answer]: https://github.com/fish-shell/fish-shell/issues/319#issuecomment-22808762
[fish-shell]: https://github.com/fish-shell/fish-shell/issues
[fonts]: https://github.com/powerline/fonts
[term-emulator]: https://en.wikipedia.org/wiki/Terminal_emulator
[term]: https://en.wikipedia.org/wiki/VT100
[tty]: https://en.wikipedia.org/wiki/Teleprinter
[mf]: https://en.wikipedia.org/wiki/Mainframe
[cc-by]: http://creativecommons.org/licenses/by/2.0/