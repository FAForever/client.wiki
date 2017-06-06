Here: Notes about installing the client from source on linux

## General

You need [faf-uid](https://github.com/FAForever/uid/releases). 

* Download the newest version 
* Put it into the `lib` folder.
* Make it executable

## Arch Linux

For the python2.7/pyqt4-based client, [python2-pyqt4-4.12-3](https://archive.archlinux.org/packages/p/python2-pyqt4/python2-pyqt4-4.12-3-x86_64.pkg.tar.xz) and `qtwebkit` is needed (qtwebkit 4 has been discontinued in arch linux for very good reasons, but we haven't managed to migrate to qt5 yet):

    sudo pacman -U 'https://archive.archlinux.org/packages/p/python2-pyqt4/python2-pyqt4-4.12-3-x86_64.pkg.tar.xz'
    sudo pacman -U 'https://archive.archlinux.org/packages/q/qtwebkit/qtwebkit-2.3.4-4-x86_64.pkg.tar.xz'

Remember to put `python2-pyqt4` into `IgnorePkg` in `pacman.conf`!

If you want a virtualenv, install `python2-virtualenv` and make sure to use `--system-site-packages` so you can use the pyqt4 installed globally:

    sudo pacman -Syu python2-virtualenv
    virtualenv2 --system-site-packages py2client