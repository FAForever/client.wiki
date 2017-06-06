Here: Notes about installing the client from source on linux

## Arch Linux

For the python2.7/pyqt4-based client, [python2-pyqt4-4.12-3](https://archive.archlinux.org/packages/p/python2-pyqt4/python2-pyqt4-4.12-3-x86_64.pkg.tar.xz) is needed:

    sudo pacman -U 'https://archive.archlinux.org/packages/p/python2-pyqt4/python2-pyqt4-4.12-3-x86_64.pkg.tar.xz'

If you want a virtualenv, install `python2-virtualenv`:

    sudo pacman -Syu python2-virtualenv