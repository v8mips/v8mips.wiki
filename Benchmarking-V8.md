## [Octane](https://developers.google.com/octane/)

Octane benchmark is Google's own V8 and is widely used in V8 development. You can retrieve it by:

    git clone https://github.com/chromium/octane.git

and simply fire up your engine with:

    cd octane
    /path/to/d8 run.js

## [JetStream](https://developers.google.com/octane/)

JetStream is a JavaScript benchmark by WebKit. Originally it is meant to be run in browser, but with a bit of hacking it can be made to run in standalone version of JavaScript. To retrieve it, execute: 

    git clone https://github.com/WebKit/webkit

In order to run the test in command line, unpack [JetStreamDocumentation.tar.gz](files/JetStreamDocumentation.tar.gz "JetStreamDocumentation.tar.gz") and copy
    
    startJetStream.sh and calculateGeoMean.py to PerformanceTests/JetStream/
    sunspiderTests.sh to PerformanceTests/JetStream/sunspider
    LLVMTests.sh to PerformanceTests/JetStream/simple

Then execute in PerformanceTests/JetStream:
    ./startJetStream.sh /path/to/d8

We tested on WebKit commit ID f2677d4, so if you have any problems, please try that commit first.

## [JSBench](http://plg.uwaterloo.ca/~dynjs/jsbench/)
JSBench can be downloaded at:

    wget http://plg.uwaterloo.ca/~dynjs/jsbench/suite/jsbench-2013.1.tar.gz

To run it, just unzip it, enter the unzipped folder and run:

    python harness.py /path/to/d8

## [Kraken](http://krakenbenchmark.mozilla.org)
You can grab Kraken from Mozilla's Mercurial repo:

    hg clone http://hg.mozilla.org/projects/kraken/

Kraken uses the SunSpider's script as a command line interface, so you can fire up Kraken like:

    cd kraken
    ./sunspider --shell=/path/to/d8 --suite=kraken-1.1