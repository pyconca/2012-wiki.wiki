### PyCon Canada - November 10th & 11th 2012
### Sign Up For Tutorials

The tutorials at PyCon Canada have a very limited capacity. If you're interested in attending one of the PyCon Canada tutorials, **please sign-up in advance below**. Note that you must already have a ticket to [PyCon Canada 2012](http://pycon.ca/) to attend.

We will also be using this list to send out any tutorial requirements (things that you should have installed on your laptop before arriving at the tutorial).

## HDF5 is for Lovers

### by Anthony Scopatz (90 minute tutorial)
### Saturday, November 10th 2012 at 10:25 am

[http://pycon.ca/schedule](http://pycon.ca/schedule) 

> HDF5 is a hierarchical, binary database format that has become a *de facto* standard for scientific computing. While the specification may be used in a relatively simple way (persistence of static arrays) it also supports several high-level features that prove invaluable. These include chunking, ragged data, extensible data, parallel I/O, compression, complex selection, and in-core calculations.

> This tutorial will discuss tools, strategies, and hacks for really squeezing every ounce of performance out of HDF5 in new or existing projects. It will also go over fundamental limitations in the specification and provide creative and subtle strategies for getting around them. Overall, this tutorial will show how HDF5 plays nicely with all parts of an application making the code and data both faster and smaller. With such powerful features at the developer's disposal, what is not to love?!

> This tutorial is targeted at a more advanced audience which has a prior knowledge of Python and NumPy. Knowledge of C or C++ and basic HDF5 is recommended but not required. This tutorial should be taken in conjunction with David Warde-Farley's Introduction to Numerical and Scientific Computing with Python tutorial below.

### Software requirements:

Recent versions of [PyTables](http://pytables.github.com/) and its dependencies [HDF5](http://www.hdfgroup.org/), [NumPy](http://numpy.scipy.org/), and [numexpr](http://code.google.com/p/numexpr/) are required for this tutorial. [Matplotlib](http://matplotlib.org/) and [IPython](http://ipython.org/) are also highly recommended.  For browsing HDF5 files, either ViTables (http://vitables.org/) or HDFView (http://www.hdfgroup.org/hdf-java-html/hdfview/) are quite useful.

To aid in the installation process, there are several free distributions of Python that include all or most of the packages covered in a one-click installer format. [Anaconda CE (Community Edition)](http://continuum.io/downloads.html) from Continuum Analytics is a good choice as  PyTables (and its dependencies) out of the box.  [EPD Free](http://www.enthought.com/products/epd_free.php) contains NumPy, IPython and Matplotlib, but the other packages will need to be installed by the user. [The full EPD](http://www.enthought.com/products/edudownload.php)  is also available for free for academics and contains everything needed for this tutorial.  Windows users may also have some luck with [Python(x, y)](http://code.google.com/p/pythonxy/), though the instructor has no experience with this distribution.

### Add your name here:

1. Anthony Scopatz (Instructor)
1. Stefan Wiechula
1. Nasser M. Abukhdeir
1. Christopher Ing
1. Greg Wilson
1. Fernando Perez
1. Scott Rostrup
1. David Warde-Farley
1. Ram Venkat
1. Ramsey D'silva
1. Zhuyi Xue
1. Eric Anderson
1. Edwin Frondozo
1. 
1. 
1. 
1. 
1. 
1. 
1. 

### Waitlist
1. 
1. 
1. 
1. 
1. 

## Introduction to Numerical and Scientific Computing with Python

### by David Warde-Farley (3 hour tutorial)
### Saturday, November 10th 2012 at 1:05 pm

[http://pycon.ca/schedule](http://pycon.ca/schedule) 

> Intended audience: beginning to intermediate Python programmers, anyone who has
written Python applications that feels they might have need of number
crunching facilities.

> This tutorial will offer an introduction to numerical data processing and
scientific computing using Python. The tutorial will revolve around NumPy,
the fundamental package for scientific computing with Python, and introduce
users to its use not only in implementing numerical algorithms but in
interfacing with legacy systems and C libraries. We will touch on scientific
visualization with matplotlib as well as other "general interest" packages
such as SciPy and scikit-learn, and discuss and demonstrate strategies for
writing high-performance numerical code that can be easily integrated into
larger Python-based applications.

### Software requirements:

Recent versions of [NumPy](http://numpy.scipy.org/), [Matplotlib](http://matplotlib.org/) will suffice for most of the tutorial. [Cython](http://www.cython.org/) will also be covered and will be useful for the later advanced portions (note that this requires a C compiler). [IPython](http://ipython.org/) and its optional dependencies pyzmq and libzmq are highly recommended.

There are several free distributions of Python that include all or most of the packages covered in a one-click installer format. The most comprehensive of these is [Anaconda CE (Community Edition)](http://continuum.io/downloads.html) from Continuum Analytics: it includes all the packages touched on in this tutorial as well PyTables, required for Anthony Scopatz's HDF5 tutorial above. It is available for Windows, Mac and Linux.

[EPD Free](http://www.enthought.com/products/epd_free.php), a free community edition of Enthought Python Distribution, contains everything in this tutorial except for Cython. High school and postsecondary students and staff are also eligible for a [free academic license](http://www.enthought.com/products/edudownload.php) for the full version of EPD courtesy of Enthought. Either option is also available for Windows, Mac or Linux.

Windows users may also have some luck with [Python(x, y)](http://code.google.com/p/pythonxy/), though the instructor has no experience with this distribution.

### Add your name here:

1. David Warde-Farley (Instructor)
1. Ashwin Panchapakesan
1. Andrey Paramonov
1. Gerrat Rickert
1. Vid Ayer
1. Chris Cooper
1. Jonathan Dobson
1. Mike Pettypiece
1. Nasser M. Abukhdeir
1. Annika Hillebrandt
1. Lance Blais
1. Yanshuai Cao
1. David Kua
1. Chris Fournier
1. Mehrdad Pazooki
1. Jeremy Banks
1. Fernando Perez
1. Jason Cornell
1. Simon Ditner
1. Ram Venkat

### Waitlist
1. Edwin Frondozo
1. Olivier Yiptong
1. Ramsey D'silva
1. Mahmoud Hashim
1. Terence Lo

## Fast, Faster, Fastest: Getting the Best Performance From Python

### by Greg Ward (2 hour tutorial)
### Sunday, November 11th 2012 at 12:55 pm

[http://pycon.ca/schedule](http://pycon.ca/schedule)

> Find and fix your performance bottlenecks. Where should you spend your time so your users don't have to spend theirs waiting for your code? Topics covered: algorithmic complexity ("big O" notation); using the right algorithm for the job; profiling to find the hot spots; micro-optimization tricks; caching vs. computing; storage hierarchies; and when/how you should turn to C.

### Software requirements:

* Python interpreter (2.7 or 3.2; bonus points if you have both)
* text editor
* Cython (optional)

### Add your name here:

1. Greg Ward (Instructor)
1. Javier de la Rosa (@versae)
1. Cameron Davidson-Pilon
1. Todd Whiteman
1. Martine Vong
1. Julien Vong
1. Matt Okura
1. Mike Pettypiece
1. Yanshuai Cao
1. Ashwin Panchapakesan
1. Chris Boothe
1. Stefan Wiechula
1. Lance Blais
1. Trevor Bekolay
1. Steve Singer
1. Fernando Perez
1. Alan Boudreault
1. Jason Cornell
1. David Warde-Farley
1. Evan Hicks
1. Ram Venkat

### Waitlist
1. Anthony Scopatz
1. Ramsey D'silva
1. Zach Aysan
1. Russell Warren
1. Amrik Singh
1. Matt Ruten
1. Zhuyi Xue
1. Terence Lo
1. Ye Liu