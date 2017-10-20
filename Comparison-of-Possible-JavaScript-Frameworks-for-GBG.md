# Possible JavaScript Frameworks

These are the candidate JavaScript frameworks that (supposedly) allow one to
use web technologies to create desktop applications.

1. [Electron](https://electron.atom.io/)
2. [NW.js](https://nwjs.io/). Documentation can be found [here](http://docs.nwjs.io/en/latest/)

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

## Maturity



### Projects

* [Light Table Editor](http://lighttable.com/)

## Documentation

I'm afraid that although introductory material will be easy to find,
more advanced subject will not be easy to find or completely covered.

As far as API reference go this is miles apart from what you can easily
find on the web for Python or C/C++. I'm afraid some methods and details
will be missing there.

## Misc
- NW.js ABI is _not_ compatible with native modules installed via ```npm install```
  (npm is the node.js package manager). I'm not really sure what 
- NW.js patched chromium to allow node.js and chromium share state.

# Electron

## Maturity

Electron is a younger project than NW.js but it was created
by a member of the NW.js team so hopefully some lessons were
applied. Also, it was much easier to find applications built
with Electron than with NW.js.

### Projects

* [Atom Text Editor](https://atom.io). Created by GitHub which 
  also created Electron.
* [Visual Studio Code](https://code.visualstudio.com/). An IDE
  created by Microsoft.
* [GitHub Desktop](https://desktop.github.com/)
* [GitKraken](https://www.gitkraken.com/) a GUI for git.

## Documentation

On the surface Electron's documentation seems to suffer from
problems similar to those that NW.js suffers from. There is a
tool to explore the API though which might help and overall the
level of documentation seems better.

# References
* [NW.js book](https://livebook.manning.com/#!/book/cross-platform-desktop-applications/chapter-1/7)
* [Electron vs. NW.js](http://tangiblejs.com/posts/nw-js-and-electron-compared-2016-edition)