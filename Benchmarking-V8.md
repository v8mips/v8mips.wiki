## [Octane](https://developers.google.com/octane/)

Octane benchmark is Google's own V8 and is widely used in V8 development. You can retrieve it by:

    git clone https://github.com/chromium/octane.git

and simply fire up your engine with:

    cd octane
    /path/to/d8 run.js

## [JSBench](http://plg.uwaterloo.ca/~dynjs/jsbench/)
JSBench can be downloaded at:

    wget http://plg.uwaterloo.ca/~dynjs/jsbench/suite/jsbench-2013.1.tar.gz

To run it, just unzip it, enter the unzipped folder and run:

    python harness.py /path/to/v8/shell

## [Kraken](http://krakenbenchmark.mozilla.org)
You can grab Kraken from Mozilla's Mercurial repo:

    hg clone http://hg.mozilla.org/projects/kraken/

Kraken uses the SunSpider's script as a command line interface, so you can fire up Kraken like:

    cd kraken
    ./sunspider --shell=/path/to/your/v8/shell --suite=kraken-1.1