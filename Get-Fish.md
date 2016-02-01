## Contents

1. [Downloading Fish](#downloading-fish)
  + [Linux](#linux)
  + [OS X](#os-x)
2. [Switching Shells](#switching-shells)
3. [Further Reading](#further-reading)

## Downloading Fish

### Linux

Before we can clone Fish from its [repository](https://github.com/fish-shell/fish-shell), we need Git and a few other tools and libraries. The following incantations will lead us to our destination.


```fish
$ cat > fish-get
sudo apt-get -y install git gettext automake autoconf \
    ncurses-dev build-essential libncurses5-dev

git clone -q --depth 1 https://github.com/fish-shell/fish-shell
cd fish-shell
autoreconf && ./configure
make && sudo make install
CTRL^D
bash < fish-get
```

Let's break this down into more digestable chunks. 

The first line `cat > fish-get` redirects `cat(1)`'s output into `fish-get`, an aptly named new file we will create to store our download / compile script. Using `cat` this way, the terminal will begin collecting input interactively, i.e, it will block until we press <kbd>CTRL^D</kbd> or <kbd>CTRL^C</kbd>. 

The next spell must look familiar if you are a Linux user, if you are not sure, you can read more about APT [here](https://en.wikipedia.org/wiki/Advanced_Packaging_Tool).

Then, we Git clone the Fish Shell repository and basically follow the recommended install [instructions](https://github.com/fish-shell/fish-shell/blob/master/README.md#autotools-build) after that.

That's it, you should be able to run `fish` from the terminal and you will be ready to swim.

```
fish
```

![Start Fish](https://cloud.githubusercontent.com/assets/8317250/12692149/c70cac18-c736-11e5-8fa6-e035de2dcfd4.gif)


### OS X

While it is entirely possible to clone and compile Fish yourself on OS X too, we are much better off using [`brew`](http://brew.sh/) to do the grunt work for us.

```fish
brew install fish
```

We are done.


## Switching Shells


### Further Reading
+ [Introducing the Fish shell by Axel Liljencrantz ca. 2005][1]


<p align=right>
<strong><sub><a href="#">TOP</a></sub></strong>
</p>


[1]: http://lwn.net/Articles/136232/