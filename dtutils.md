# DTUTILS

## NAME

dtutils

## SYNOPSIS

A Darktable lua utilities library

## USAGE
```lua
local du = require "lib/dtutils"
```
## DESCRIPTION

**dtutils** provides a common library of functions used to build
lua scripts.

## RETURN VALUE

**du**- _library_ - the library of functions

## FUNCTIONS

### [check_min_api_version](http://github.com/darktable-org/lua-scripts/wiki/check_min_api_version)

check the minimum required api version against the current api version

### [check_os](http://github.com/darktable-org/lua-scripts/wiki/check_os)

check that the operating system is supported

### [join](http://github.com/darktable-org/lua-scripts/wiki/join)

join a table of strings with a specified separator

### [prequire](http://github.com/darktable-org/lua-scripts/wiki/prequire)

a protected lua require

### [spairs](http://github.com/darktable-org/lua-scripts/wiki/spairs)

an iterator that provides sorted pairs from a table

### [split](http://github.com/darktable-org/lua-scripts/wiki/split)

split a string on a specified separator

## SEE ALSO

[dtutils.debug](https://github.com/darktable-org/lua-scripts/wiki/debug), [dtutils.file](https://github.com/darktable-org/lua-scripts/file.lua), [dtutils.log](https://github.com/darktable-org/lua-scripts/log.lua), [dtutils.string](https://github.com/darktable-org/lua-scripts/string.lua), [dtutils.system](https://github.com/darktable-org/lua-scripts/system.lua)

## LICENSE

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 3 of the License, or
(at your option) any later version.
This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.
You should have received a copy of the GNU General Public License
along with this program.  If not, see <http://www.gnu.org/licenses/>.

## COPYRIGHT

Copyright (C) 2016 Bill Ferguson <wpferguson@gmail.com>.
Copyright (C) 2016 Tobias Jakobs
