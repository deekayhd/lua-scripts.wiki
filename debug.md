# DTUTILS.DEBUG

## NAME

dtutils.debug

## SYNOPSIS

debugging helpers used in developing darktable lua scripts

## USAGE
```lua
local dd = require "lib/dtutils.debug"
```
## DESCRIPTION

dtutils.debug provides an interface to the darktable debugging routines.

## RETURN VALUE

**dd** - _library_ - the darktable lua debugging helpers

## FUNCTIONS

### [dprint](https://github.com/darktable-org/lua-scripts/wiki/dprint)

pass a variable to darktable.debug.dump and print the results to stdout

### [new_tracepoint](https://github.com/darktable-org/lua-scripts/wiki/new_tracepoint)

create a function returning a tracepoint

### [terse_dump](https://github.com/darktable-org/lua-scripts/wiki/terse_dump)

set darktable.debug.known to shorten all image dumps to a single line

### [tracepoint](https://github.com/darktable-org/lua-scripts/wiki/tracepoint)

print out a tracepoint and dump the arguments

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

Copyright (c) 2014 Jérémy Rosen  
Copyright (c) 2016 Bill Ferguson
