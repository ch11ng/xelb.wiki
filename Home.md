# Overview
Todo

# How it works
Todo

# Get involved
## Prerequisites
Please note that the development of XELB sticks to the master branch of Emacs in its official git repo, so you must build Emacs from source or install a snapshot binary package. You also need to install a latest stable version of Emacs to ensure that your changes also work for normal users. Other preparations include:

+ Make yourself familiar with the EIEIO/cl-generic system. Note that there are some significant differences between EIEIO in Emacs 25 and 24, so be careful with this.

+ Get the latest X11 specification files corresponding to the libraries you want to change from x.org.

## Tips on debugging
Apart from the conventional debugging techniques, you may find the following tips useful.

+ Put the following lines in you `~/.emacs` to track errors in time. Uncomment the last line if Emacs ever freezes (in which case you may need to press `C-g` several times).

``` elisp
(setq debug-on-error t)
(setq edebug-all-forms t)
;; (setq debug-on-quit t)
```

+ Set `xcb:debug-on` to `t` to enable more verbose output. This debug symbol is not intensively used in our code currently, but it should be regarded in future development.