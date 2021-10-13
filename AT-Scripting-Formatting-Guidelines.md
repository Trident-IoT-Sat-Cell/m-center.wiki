# 1. Introduction
This document provides a set of rules and recommendations that will support the production of source code of uniform, high quality in all domains. It is intended as a reference document for scripts developers.

It is the m-center GitHub repository manager's responsibility to ensure scripts developed for an m-center meet this requirement. 

When editing a file, apply the referred coding convention and, in general, follow the existing style within the file.

# 2. Coding Convention
All the below-mentioned sections should be followed.

## Script Organization  
A _script_ consists of various sections that should be separated by several blank lines. Although there is no maximum length limit for script files, files with more than about 1000 lines are cumbersome to deal with. Lines longer than 100 columns are not handled well by all terminals and editors (and even the human OCR mechanism tends to fail) and should be avoided if possible.

## Directory naming convention
Knowledge-based names for directories are finalized and updated on the GitHub repository. Each new script (.atl) shall be saved in one of these directories. 
If required the \cell_module directory can contain scripts or subdirectories for sub-components. 

## Script naming convention 
File names shall start with a module name denoted by lowercase letters and an underscore, if applicable, followed by an optional component or feature name denoted by lowercase letters and an underscore, followed by an additional qualifier segment consisting of a mixed case, but starting with a lowercase letter:
The module/component name prefix should be short (e.g., 4-6 letters) but unique in the system.
\
\<directory_name\>_\<supported module\>_\<short description\>_\<complexity level\>

* directory_name: knowledge-based directory name.
* supported module: ALL for all modems or modem name in case of a specific script.
* short description: Short description of script functionality.
* complexity_level: basis or advance. 

E.g., GitHub directory path m-center/at_scripts/cell_modem/ contains script:\
          **cellModem_all_readNameAndFirmware_basic.atl**

## Script header
All AT scripts shall begin with the following legal headers:

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\**\*\*\*\*\*\*\
\*  Copyright (c) 2021 u-blox AG, Thalwil, Switzerland.\
\*\
\* Licensed under the Apache License, Version 2.0 (the "License");\
\* you may not use this file except in compliance with the License.\
\* You may obtain a copy of the License at\
\* \
\* http://www.apache.org/licenses/LICENSE-2.0\
\* \
\* Unless required by applicable law or agreed to in writing, software\
\* distributed under the License is distributed on an "AS IS" BASIS,\
\* WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\
\* See the License for the specific language governing permissions and\
\* limitations under the License.\
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\**\*\*\*\*\*\*\
\* Synopsis:		CellModem_ALL_ReadNameAndFirmware_Basic.atl\
\* Version:		1.0\
\* Author:		<name>\
\* Description:	\
\*		This Script has a purpose to read modem name, firmware version \
\*		and submodule series.\
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\**\*\*\*\*\*\*\
\* Modules:		All Products\
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\**\*\*\*\*\*\*/

# 3. Naming Conventions
This section provides the general naming rules that shall be used for identifiers.
As a general rule when using compound words, the underscore character must be used to separate the single words.

For the script writer the scripting language follows the widely known syntax of C/C++, but without the need to worry about pointers and memory leaks. Contrary to most scripting languages, AngelScript uses the common C/C++ datatypes for more efficient communication with the host application.
## Function Name
Function names must be defined in **lower-case**, must use the underscore as a word separator, and shall contain: the module name, the feature name, optionally a verb, and optionally one or more nouns.
The format shall be:

\<module_name\>_\<feature_name\>_\<verb\>_\<nouns\>

## Variables
General rules for variables:

* All characters in variable names shall be **lower_case**
* Underscores shall be used to separate words
* Names shall have readability and understandability, but keep them short (< 32 chars)
* Variable names shall be nouns or noun phrases.

E.g.,
bool write_enable = true;

# 4. Code layout
A consistent layout is important for promoting readability throughout the entire project and for helping new developers to quickly understand the code.

## Line length
Code lines including comments or comments appended to the code line should not exceed a length of 120 characters. Keeping wherever possible the line length below 80 characters is a good practice.
It is recommended to set your editor markers/rulers accordingly.

## Tab and indent
Each indentation consists of 2 blanks, TAB character is not allowed and must be replaced with 2 blanks (ASCII code 32, see your editor's configuration options).