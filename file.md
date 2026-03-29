# DTUTILS.FILE

## NAME

dtutils.file

## SYNOPSIS

common darktable lua file functions

## USAGE
```lua
local df = require "lib/dtutils.file"
```
## DESCRIPTION

The **dtutils.file** library provides common file manipulation functions used in
constructing darktable lua scripts

## RETURN VALUE

**df** - _library_ - the file functions

## FUNCTIONS

### [check_if_bin_exists](https://github.com/darktable-org/lua-scripts/wiki/check_if_bin_exists)

check if an executable exists

### [check_if_file_exists](https://github.com/darktable-org/lua-scripts/wiki/check_if_file_exists)

check if a file or path exist

### [chop_filetype](https://github.com/darktable-org/lua-scripts/wiki/chop_filetype)

remove a filetype from a filename

### [create_unique_filename](https://github.com/darktable-org/lua-scripts/wiki/create_unique_filename)

create a unique filename from the supplied argment

### [executable_path_widget](https://github.com/darktable-org/lua-scripts/wiki/executable_path_widget)

create a widget to get executable path preferences

### [file_copy](https://github.com/darktable-org/lua-scripts/wiki/file_copy)

copy a file to another name/location

### [file_move](https://github.com/darktable-org/lua-scripts/wiki/file_move)

move a file from one directory to another

### [filename_increment](https://github.com/darktable-org/lua-scripts/wiki/filename_increment)

add a two digit increment to a filename

### [get_basename](https://github.com/darktable-org/lua-scripts/wiki/get_basename)

get the filename without the path or extension

### [get_executable_path_preference](https://github.com/darktable-org/lua-scripts/wiki/get_executable_path_preference)

return the path to an executable from a preference

### [get_filename](https://github.com/darktable-org/lua-scripts/wiki/get_filename)

get the filename and extension from a file path

### [get_filetype](https://github.com/darktable-org/lua-scripts/wiki/get_filetype)

get the filetype from a filename

### [get_path](https://github.com/darktable-org/lua-scripts/wiki/get_path)

get the path from a file path

### [mkdir](https://github.com/darktable-org/lua-scripts/wiki/mkdir)

create the directory(ies) if they do not already exists

### [rmdir](https://github.com/darktable-org/lua-scripts/wiki/rmdir)

recursively remove a directory

### [sanitize_filename](https://github.com/darktable-org/lua-scripts/wiki/sanitize_filename)

make a filename safe to pass as an argument

### [set_executable_path_preference](https://github.com/darktable-org/lua-script/wiki/set_executable_path_preference)

set a preference for the path to an executable

### [split_filepath](https://github.com/darktable-org/lua-scripts/wiki/split_filepath)

split a filepath into parts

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

Copyright (C) 2016 Bill Ferguson <wpferguson@gmail.com>  
Copyright (C) 2016 Tobias Jakobs
