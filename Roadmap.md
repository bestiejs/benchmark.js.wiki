# Roadmap

## Benchmark.js core

* Send normalized results (0-100) to Browserscope instead of raw numbers to compensate for CPU diffs etc — note that this would mess up pages with only 1 test
* API design — can it be improved?

## jsPerf and `ui.js`

* Better Browserscope integration (e.g. highlighting of results), maybe by using their API to fetch results as JSON and then parse them on our end

## General

* More examples and demos
* Rewrite famous benchmark suites :)
* Create a Benchmark.js [Firebug extension](http://getfirebug.com/wiki/index.php/Firebug_Extensions) for super-simple quick benchmarking