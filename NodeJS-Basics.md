# Install

* Install nodejs from nodejs.org.
    * Linux/iOS: Use nvm (node version manager: https://github.com/creationix/nvm) instead to mangage different nodejs versions on a single client.
* From console:
    node --version
should print the nodejs version installed.

# First steps

* code is written to js files
* Include a module
    const MODULE = require([module name]);
* Export a module:
    module.exports = [var/const/...];

* nodejs modules:
    * http, https
    * fs, os, net, path, url, ...
    * ...
