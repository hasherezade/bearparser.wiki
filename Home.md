bearparser
==========

Portable Executable parsing library<br/>

Requires:
+ Qt5 SDK<br/>
+ Qt5 Core<br/>
+ cmake http://www.cmake.org/<br/>

#  How to build:

##  Prerequisites

Install: 
1. [Git](https://git-scm.com/downloads)
2. [CMake](https://cmake.org/download/)
3. [Qt 5](https://www.qt.io/download) 

##  Clone the repository

(On Windows, run Git Bash first.)

```
git clone https://github.com/hasherezade/bearparser.git
```

Now you have the latest sourcecode in `bearparser` directory.

##  Build the source code

###  On Linux:

```
cd bearparser
./build.sh
```

If everything went fine, you will see at the end:

```
[100%] Built target bearcommander
Install the project...
-- Install configuration: ""
-- Installing: /[your path]/bearparser/build/bearcommander
```

Done!
You can test it running the commander:

```
./build/bearcommander [optional: path to exe]
```

More about <b>bearcommander</b>:<br/> https://github.com/hasherezade/bearparser/wiki/bearcommander
