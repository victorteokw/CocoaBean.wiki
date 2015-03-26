* Make sure you have ruby >= 2.1 installed.
``` bash
if which ruby; then
  echo "Ruby found"
else
  echo "Ruby not found"
fi
```
Ruby official installing instruction is [here](https://www.ruby-lang.org/en/documentation/installation/).


* Make sure you have Xcode and Xcode command line tool installed. 
You may download it from Mac App Store.
Open Xcode -> Preferences -> Use command line tool.

* Make sure you have bundler installed.
The installation is rather simple:
``` bash
gem install bundler
```
The usage of bundler is [here](http://bundler.io).

* Checkout this project and `bundle install`
This command will install all the dependency gems.

The web component is written in coffeeScript, usage of coffeeScript is [here](http://coffeescript.org).

The Apple native component is written in mixed javaScript and Objective-C. 

The guide of Objective-C is [here](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/ProgrammingWithObjectiveC/Introduction/Introduction.html#//apple_ref/doc/uid/TP40011210)

This project uses rake. You may consider it as 'ruby make'. Documentation for rake are [here](http://docs.seattlerb.org/rake/)