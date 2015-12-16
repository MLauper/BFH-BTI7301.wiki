# Documentation

## Installation Developement Environment
This section describes the installation and configuration to run lisp, fuse, slime, etc.

### Emacs (editor)
`apt-get install emacs`

### SBCL (Lisp runtime)
`apt-get install sbcl`

### Quicklisp (Lisp Library Manager)
`apt-get install curl`

`curl -O https://beta.quicklisp.org/quicklisp.lisp`

`sbcl --load quicklisp.lisp`

`(quicklisp-quickstart:install)`

`(ql:add-to-init-file)`

### Add Melpa package repository
http://melpa.org/#/getting-started

Add to ~/.emacs

```
(require 'package) ;; You might already have this line
(add-to-list 'package-archives
             '("melpa" . "https://melpa.org/packages/"))
(when (< emacs-major-version 24)
  ;; For important compatibility libraries like cl-lib
  (add-to-list 'package-archives '("gnu" . "http://elpa.gnu.org/packages/")))
(package-initialize) ;; You might already have this line
```

### Slime
`pack-inst Ret slime`

Add to .emacs:

`(setq inferior-lisp-program "/usr/bin/sbcl")`

### Add fuse c-code
apt-get install fuse
apt-get install libfuse-dev

apt-get install libfuse-dev

### Install gcc
apt-get install gcc

### Load cl-fuse-meta-fs
`(ql:quickload "cl-fuse-meta-fs")`

### Install quickproject
`(ql:quickload "quickproject")`

### Make Project Skeleton
`(quickproject:make-project #p"~/code/BFH-BTI7301/" :depends-on '(cl-fuse))`

### Run sample code
https://raw.githubusercontent.com/fb08af68/cl-fuse-meta-fs/master/lisp-meta-fs-test.lisp

Copy code into slime / sbcl console. Running sbcl --load lisp-meta-fs-test.lisp also works fine.
C-c C-k doesn't work. I don't see the difference between pasting the code in the console and compile-and-load.

## External Documentation
API cl-fuse: http://quickdocs.org/cl-fuse/api

API cl-fuse-meta-fs: http://quickdocs.org/cl-fuse-meta-fs/api

Tutorial Common Lisp Object System CLOS
=======================================

http://www.gigamonkeys.com/book/object-reorientation-classes.html

http://cl-cookbook.sourceforge.net/clos-tutorial/

http://www.aiai.ed.ac.uk/~jeff/clos-guide.html