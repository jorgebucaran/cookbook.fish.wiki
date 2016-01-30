## Contents

1. Downloading Fish

### Linux

I don't run a dedicated Linux box, but I can get quickly up to speed using one from the extremely convenient base boxes available for at [Vagrantbox.es](http://www.vagrantbox.es/).

If you want to try Fish before installing it into your system, you can use this method.

Be sure to have [Vagrant](https://www.vagrantup.com/downloads.html) installed and then carry on as follows:

```
vagrant box add precise32 http://files.vagrantup.com/precise32.box
vagrant init precise32
vagrant up
vagrant ssh
uname
$ Linux
```

![Vagrant Box Setup](https://cloud.githubusercontent.com/assets/8317250/12690727/f2366ed2-c728-11e5-8080-5ee0987cd47e.gif)

And we're in! This box is running GNU bash so the next step is to download and compile Fish.

Before we can even clone Fish from its [repository](https://github.com/fish-shell/fish-shell), we need Git and a few other tools and libraries. The following incantations will lead you to our destination.

```bash
$ cat > fish-get
sudo apt-get -y install git gettext autoconf ncurses-dev \
    build-essential libncurses5-dev

FISH_SOURCE="src/fish"
FISH_REMOTE="https://github.com/fish-shell/fish-shell"

mkdir -p "${HOME}/src"
git clone -q --depth 1 $FISH_REMOTE "${HOME}/${FISH_SOURCE}"
cd "${HOME}/${FISH_SOURCE}"
autoreconf && ./configure --without-xsel
make && sudo make install

CTRL^D
bash < fish-get
```

![Compiling Fish on Linux](https://dl.dropboxusercontent.com/content_link/bpPstNYitV82L2oxDox8L0KOccKG4tw3ZyJQ8njf9VxBrOkT2JFZIR7DhK5TVfGs/file)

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