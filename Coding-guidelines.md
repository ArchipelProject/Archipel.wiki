This page describe the way we code on Archipel. In order to avoid to make code weird sometimes, please follow the following guidelines.

## Cappuccino Coding Guidelines
The client is written in Cappuccino. We mainly follow the [[Cappuccino Coding Guidelines|http://cappuccino.org/contribute/coding-style.php]]. So you must read it.
We only differ on the following points:

* We use underscored class variables names, even if we are not working on the Cappuccino Framework itself.
* We **sort alphabetically** the class variables according to differents groups (see below)
* We do not use underscored variables names for outlets.
* We use **explicit variables names** (same as in Cappuccino, but so important)!
* We **DO NOT** use tabs. Use 4 spaces indentation
* We align values when declaring several variables (see below)
* We alphabetically sort imports and we first import \<Frameworks/Stuff.j\> then "ourstuff.j"
* All your code must successfully pass the [[capp_lint tests|https://github.com/aparajita/capp_lint]]
* Only one class per file

For example, this is good:
    
    @import <AppKit/Appkit.j>
    @import <StropheCappuccino/StropheCappuccino.j>
    
    @import "mystuff.j"
    
    /*! @ingroup mygroup
        class description
    */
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
    
    /*!
    describe the what the message do.
    @param aParameter CPString that contains the parameter
    @return something awesome
    */
    - (void)performAwesomeness:(CPString)aParameter
    {
        var spam = @"spam",
            egg  = @"egg";
        // do stuff
        return something;
    }
    @end

And this, is (SO) bad:
    
    @import <StropheCappuccino/StropheCappuccino.j>
    @import "mystuff.j"
    @import <AppKit/Appkit.j>
    
    @implementation MyAwesomeAwesomenessController: CPObject {
        @outlet CPTextField textFieldName;
        CPString _bar;
        CPString _foo;
        @outlet CPView viewAwesomeStuff;
        CPArray arrayOfThings @accessors();
        CPString name @accessors();
        CPNumber _numberOfThings;
    }
    
    -(void) performAwesomeness : (CPString) aParameter {
        var spam = @"spam";
        var egg  = @"egg";
        var i, j, k;
        // do stuff
        return something
    }

## Python Coding Guidelines

We are more flexible with the coding style of archipel agent and modules. The golden rule is you must pass [[pyflakes|http://pypi.python.org/pypi/pyflakes] test.

* We use explicit variables names
[TODO]
