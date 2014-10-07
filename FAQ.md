## Installation

### Is there a package available for my XYZ GNU/Linux distribution?

We don't provide binaries but source code, either via [GitHub](https://github.com/pytrainer/pytrainer) or [tarball file](https://github.com/pytrainer/pytrainer/tags). Nevertheless some people do take care about building packages for some popular GNU/Linux distributions:
* Debian: http://packages.debian.org/search?keywords=pytrainer
* Ubuntu: https://launchpad.net/ubuntu/+source/pytrainer
* Fedora: https://admin.fedoraproject.org/pkgdb/packages/name/pytrainer 

### Does pytrainer run on other operating systems like MS Windows or Mac OS?

We don't have any evidence yet, but it might be. Please check following tutorials and come back with your output:
* Windows: py2exe
* Mac OS: Python on Mac 

### How do I install pytrainer to a different location?

* You will need download the [tarball file](https://github.com/pytrainer/pytrainer) or [git source](https://github.com/pytrainer/pytrainer)
* Extract the source files and change to the pytrainer directory (the one with `setup.py` in it)
* Install with `python setup.py install --prefix /location/to/install/pytrainer`

### How do I uninstall pytrainer?

Unfortunately [there is no uninstall method available yet](http://bugs.python.org/issue4673), so you have to remove files (and directories) manually. Location may change depending on the GNU/Linux distribution you use, but on Fedora 19, here you are the following files (after inspecting setup.py file):

* Directories:

    Packages/modules -> `/usr/lib/python<python_version>/site-packages/pytrainer`

    Data files -> `/usr/share/pytrainer`

    User configuration -> `$HOME/.pytrainer`

* Files:

    Executable script -> `/usr/bin/pytrainer`

    Desktop entry -> `/usr/share/applications/pytrainer.desktop`

    Pixmap file -> `/usr/share/pixmaps/pytrainer.png`

    Egg file -> `/usr/lib/python<python_version>/site-packages/pytrainer-<pytrainer_version>_dev-py<python_version>.egg-info`


## Problems

### It doesn't work, what should I do?

If you encounter a problem with pytrainer, please let us know so we can fix and improve things. To help us please start pytrainer in debug mode (`-d`) from a terminal window and provide:

1. the log file `~/.pytrainer/log.out`
1. if you are having a problem with importing
            please specify which plugin you are using
            the tmp file if created `~/.pytrainer/tmp/*` 
1. the exact errors and any other output in terminal window
1. if any errors are present in the GUI, please include a screenshot 

You can either send this information to the developers mail list (pytrainer-devel@lists.sourceforge.net), or create a [ticket](https://github.com/pytrainer/pytrainer/issues)

## External dependencies

* How can I get working [garmintools](http://code.google.com/p/garmintools/) version?

It is already available on most popular GNU/Linux distributions (debian, fedora) but you can always download source code and install yourself. 

* How can I get working [GPSBabel](http://www.gpsbabel.org) version? 

* Why do I need Firefox installed?

Actually you don't need it. What is necessary to embed [GMaps](https://maps.google.com) or [OSM](http://www.openstreetmap.org) in pytrainer is [XULRunner](https://developer.mozilla.org/en/XULRunner)

* Which database does pytrainer use?

Currently both [MySQL](http://www.mysql.com/) and [SQLite](http://www.sqlite.org) are supported, but latter one is preferred. 

## Python version

Pytrainer is (as 2014/10/07) a Python 2.x application, so when trying to execute on Python 3.x some [unexpected errors may show up](https://github.com/pytrainer/pytrainer/issues/41) :

```python
$ pytrainer -i
  File "/usr/bin/pytrainer", line 84
    print "data_path: " + data_path
                      ^
SyntaxError: invalid syntax
```

So please [check which python version is selected](http://stackoverflow.com/questions/3877126/running-multiple-python-version) on your system or [force it in shebang](http://stackoverflow.com/questions/2429511/why-do-people-write-usr-bin-env-python-on-the-first-line-of-a-python-script).

## Connectivity

* Pytrainer can't connect to USB port

* I retrieve nothing from device attached to USB port 

## Importing activities

* Can pytrainer retrieve activities from my device X?

Please check our [supported devices entry](https://github.com/pytrainer/pytrainer/wiki/Supported-devices).

* How can I import activities from newest Garmin Forerunner devices?

Those devices store activities in FIT files and when plugged to your computer, they are available under following path (Garmin Forerunner 210):

`/run/media/<username>/GARMIN/Garmin/Activities`

In pytrainer: `File` -> `Import`. Then select `Import from file` tab and click on the `Add` button to launch file selection window. It is possible to select multiple files.

* Only `Manual` appears as trigger method when importing activities from FIT files, why?

It seems that [FIT files format](http://www.thisisant.com/resources/fit) does not use "TriggerMethod" element in "Lap" type, so value is set to "Manual".