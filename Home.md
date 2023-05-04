bearparser
==========

Portable Executable parsing library<br/>

Requires:
+ Qt5 SDK<br/>
+ Qt5 Core<br/>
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
./commander/bearcommander [optional: path to exe]
</pre>
More about <b>bearcommander</b>:<br/> https://github.com/hasherezade/bearparser/wiki/bearcommander
