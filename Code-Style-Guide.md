Heavily inspired by the [SFML Style Guide](https://www.sfml-dev.org/style.php)
# General #
* C++17 is used

## Labels ##
**Header label:**

	////////////////////////////////////////////////////////////
	// Headers
	////////////////////////////////////////////////////////////

**Attributes label:**

	////////////////////////////////////////////////////////////
	// Member data
	////////////////////////////////////////////////////////////

# Header files #
Extension: .hpp
1. License block
2. Opening include guard
3. Include Headers
4. Opening namespace `pc`
5. Content
6. Closing namespace `pc`
7. Closing include guard
8. Extended class comment
## License block ##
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
## Include Guards ##
The include guards following the format 'NAMESPACES_CLASSNAME'. Please note, that all namespaces are included, but seperated using the `_` char.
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

## Includes ##
Header get a introduction label in front.  
Headers are alphabetically sorted, but allways following the order:
1. ITLengine headers
2. Dependency headers
3. Standard library headers

**Example:**

	////////////////////////////////////////////////////////////
	// Headers
	////////////////////////////////////////////////////////////
	#include "Menue.hpp"
	
	#include <SFML\Window.hpp>
	#include <SFML\Graphics.hpp>
	
	#include <vector>
	#include <memory>

## Class Definitons ##
1. Public block
2. Protected block
3. Private block

## Comments and Documentation ##
* Since the doc generating tool isn't decided yet the introduction arguments aren't finally set. Use the temporary arguments instead:
  * param
  * remark
  * returns
  * see
  * class
* Everything should be documented
* The first phrase has no dot
* Doc arguments are grouped together
* Empty line between groups
* Only single line comments
* Important block comments (e.g. doc) have delimiting lines before and after, each composed of 60 slashes
* Doc comments using `///`
* Empty line at the end of a doc comment
* Attribute and enum comments are inline
* Class doc is split into a short introduction sentence and a big description
* Examples are nice, but may included later

**Block Comments:**

	////////////////////////////////////////////////////////////
	// Comment
	////////////////////////////////////////////////////////////

**Function Comments:**

	////////////////////////////////////////////////////////////
	/// Adds a item to the gui draw list
	///
	/// Adds a shared pointer of the sf::Drawable to it's internal
	/// gui draw list.
	///
	/// param object shared_ptr to the drawable
	/// 
	/// remark: Be carefull about the drawable object and let it
	/// stay allive, although it's a shared_ptr, we may expect
	/// then a few issues related to the draw list.
	///
	////////////////////////////////////////////////////////////
	void addGUI(std::shared_ptr<sf::Drawable> gui_element);

**Class Documentation Block:**

	////////////////////////////////////////////////////////////
	/// Class that gives a highlevel draw-API
	///
	////////////////////////////////////////////////////////////
	class Rendering {
		...
	};
	////////////////////////////////////////////////////////////
	/// class pc::Rendering
	/// 
	/// The Rendering class is one of the foundational classes in
	/// this engine. It allows you to render sf::Drawables and the
	/// gui (wheter it is imgui or in the future cegui).
	/// 
	/// As the engine is this class not completed yet, what means
	/// that it is constantly improved, changed and/or updated.
	/// 
	/// ToDos:
	///  - Animation controlling
	///  - Time handling
	///  - Constant refresh time
	///  - View handling
	///  - Optimisations on the use of textures etc.
	///  - General optimisations, due it's proably the most time-
	///		critical class
	/// 
	////////////////////////////////////////////////////////////

**Attributes and Enums:** (you get effectivly a table)

	bool                                        draw_imgui = false; /// States if imGui should be drawn
	std::vector<std::shared_ptr<sf::Drawable>>  draw_list;          /// Contains pointers to the objects, that should be drawn
	std::vector<std::shared_ptr<sf::Drawable>>  gui_list;           /// Contains pointers to the objects, that should be drawn as gui (in foreground)
	sf::Vector2f                                offset;             /// The absolut position the view has to (0,0)
	std::string                                 title = "PnCAE";    /// Stores the title of the window, as it is possible required when recreating the window
	sf::View                                    view;               /// Our Camera that we are controlling
	sf::RenderWindow                            window;             /// Window we are rendering to
	float                                       zoom_level = 1.f;   /// The absolut zoom_level to the initated one

# Syntactical Conventions #
## Naming Conventions ##
       Type               Convention
    file name          PascalCase
    namespace          PascalCase (except pc, mb, cs)
    type               PascalCase
    function, method   camelCase
    variable           underscore_naming

## Indentation ##
Tabs are used

## Space ##
1. Parenthesis are preceded and followed by a space
2. Rule 1. is not applied to function calls and declarations
3. A space precedes and follows binary operators and assignment operators
4. A space follows a comma
5. No space between a type and its reference & or pointer * specifier
6. When colon is used for inheritance or with an access modifier it is surrounded by a space on both sides
7. No space at the end of lines

## Declaration ##
`const` is placed before the type when possible. See above for an example.

## Lines ###
1. Extra line at the end of a file
2. One instruction per line
3. Definitions are followes by an empty line
4. Braces are placed in the same line
5. If a line is too long: Break intelligently

## Blocks ##
Blocks are always indented by one extra level.

## if else Statements ##
If possible is the one-line version used.