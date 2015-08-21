bearparser
==========

Portable Executable parsing library<br/>
WARNING: this is an early beta version, some elements are unfinished!<br/>
Please report any bugs and remarks to: hasherezade@op.pl<br/>

Requires:
+ Qt SDK (qt-sdk)<br/>
+ Qt4 Core (libqt4-core)<br/>
+ cmake http://www.cmake.org/<br/>

How to build (example step-by-step):
===
<pre>
mkdir re-bear
git clone https://github.com/hasherezade/bearparser.git
mkdir build
cd build
cmake -G [some generator] ../bearparser/
make
</pre>
Done!
You can test it running the commander:<br/>
<pre>
./commander/bearcommander [optional: path to exe]<br/>
</pre>
More about <b>bearcommander</b>:<br/> https://github.com/hasherezade/bearparser/wiki/bearcommander

Sneak preview
===
<b>If you don't want to build</b>, but just see it in action, here is a sample build of <b>bearcommander</b> (experimental!!!)<br/>
http://hasherezade.net/bcmd.zip<br/>
platform: Windows, 32bits:<br/>
requires: Microsoft Visual C++ 2010 Redistributable Package</br>