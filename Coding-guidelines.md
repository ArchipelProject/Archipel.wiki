This page describe the way we code on Archipel. In order to avoid to make code weird sometimes, please follow the following guidelines.

## Cappuccino Coding Guidelines
The client is written in Cappuccino. We mainly follow the [[Cappuccino Coding Guidelines|http://cappuccino.org/contribute/coding-style.php]]. So you must read it.
We only differ on the following points:

* we use underscored class variables names, even if we are not working on the Cappuccino Framework itself.
* we **sort alphabetically** the class variables according to differents groups (see below)
* we do not use underscored variables names for outlets.
* And (same as in Cappuccino, but so important) we use **explicit variables names**!
* We **DO NOT** use tabs. use 4 spaces indentation
* We align value when declaring several variables (see below)

For example:

    @implementation MyAwesomeAwesomenessController : CPObject
    {
        @outlet CPTextField textFieldName;
        @outlet CPView      viewAwesomeStuff;
    
        CPArray             _arrayOfThings      @accessors(getter=arrayOfThings);
        CPString            _name               @accessors(property=name);
    
        CPNumber            _numberOfThings;
        CPString            _bar;
        CPString            _foo;
    }
    
    - (void)awakeFromCib
    {
        // do stuff
    }

All your code must successfully pass the [[capp_lint tests|https://github.com/aparajita/capp_lint]].

## Python Coding Guidelines
[TODO, but globally you must pass pyflakes test]
