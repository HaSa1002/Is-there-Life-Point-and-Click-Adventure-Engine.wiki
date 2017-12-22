# Code Style Guide #
Heavily inspired by the [SFML Style Guide](https://www.sfml-dev.org/style.php)
## General ##
* C++11 is used
## Header files ##
Extension: .hpp
1. License block
2. Opening include guard
3. Include Headers
4. Opening namespace `pc`
5. Content
6. Closing namespace `pc`
7. Closing include guard
8. Extended class comment
### License block ###
	////////////////////////////////////////////////////////////
	// 
	// ITLengine - Is there Life? Point and Click Adventure Engine
	// Copyright (c) 2017 Johannes Witt (johawitt@outlook.de)
	//
	// Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation
	// files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify,
	// merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is
	// furnished to do so, subject to the following conditions:
	//
	// The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
	//
	// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT
	// LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN
	// NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
	// WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
	// SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
	//
	////////////////////////////////////////////////////////////
### Include Guards ###
The include guards following the format 'NAMESPACES_CLASSNAME'. Please note, that all namespaces are included, but seperated using the `_`char.  
**Example:**  
     #ifndef PC_RENDERING
     #define PC_RENDERING
     //Very important code ...
     #endif // !PC_RENDERING  
**or**  
     #ifndef PC_LVLEDITOR_MAINMENUE
     #define PC_LVLEDITOR_MAINMENUE
     //Very important code ...
     #endif // !PC_LVLEDITOR_MAINMENUE  
### Includes ###