## Contents

1. Downloading Fish

### Linux

I don't run a dedicated Linux box, but I can get quickly up to speed using one from the extremely convenient base boxes available in [Vagrantbox.es](http://www.vagrantbox.es/).

My virtual box is running GNU bash, but before I can even clone Fish from its [repository](https://github.com/fish-shell/fish-shell), I need Git and a few other tools and libraries. The following incantations will lead us to our destination.


```fish
$ cat > fish-get
sudo apt-get -y install git gettext automake autoconf \
    ncurses-dev build-essential libncurses5-dev

git clone -q --depth 1 https://github.com/fish-shell/fish-shell
cd fish-shell
autoreconf && ./configure --without-xsel
make && sudo make install
CTRL^D
bash < fish-get
```

See output **[here](https://dl.dropboxusercontent.com/content_link/XPH1WY6NmqftBkxPwerXkzD0Jj2hQl5ZDfgiPmRZoGaIZsTuDGkQVBBPjZ9angIz/file)**.

That's it, now run `fish` from the terminal and you will be ready to swim.

```
fish
```

![Start Fish](https://cloud.githubusercontent.com/assets/8317250/12692149/c70cac18-c736-11e5-8fa6-e035de2dcfd4.gif)


### OS X

2. Switching to Fish


### Further Reading
+ [Introducing the Fish shell by Axel Liljencrantz ca. 2005][1]



[1]: http://lwn.net/Articles/136232/