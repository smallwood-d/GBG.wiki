# Possible JavaScript Frameworks

These are the candidate JavaScript frameworks that (supposedly) allow one to
use web technologies to create desktop applications.

1. [Electron](https://electron.atom.io/)
2. [NW.js] (https://nwjs.io/). documentation can be found [here](http://docs.nwjs.io/en/latest/)

# Criteria

This list is copied from issue #14.

* Maturity: does it have a proven track record? Who uses it? How long is it available?
* Availability of documentation to make our life easier.
* How easy it is to make it a web application as well as a desktop application?
* Is it possible to interface with git? How easy is it? (this might  
  not depend on the "framework" but maybe it does, I don't know...)
* Graphical fidelity.
* Portability. How easy it is to get running on a mac? linux? windows?  
  Does it take the operating system's native appearance for windows, scroll bars and such?
* How fast does it draw on the screen?
* Does it support the browser and creating applications?
* What version of JS is supported?
* What tools are available? IDEs? Debuggers?

# NW.js

## Points
- NW.js ABI is _not_ compatible with native modules installed via ```npm install```
  (npm is the node.js package manager). I'm not really sure what 