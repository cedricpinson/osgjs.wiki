# JavaScript CodeStyle

Use tool like jshint and jsbeautify, the project comes with configuration, unittest will not pass if you dont respect coding style.

## General Provisions

- A new line should be  LF.
- Indentation should be space.
- No extra spaces at the end of lines (set up your text editor, so that it removes extra spaces when saving).

## Naming

Naming should be as descriptive as possible. The only exception is the indexing variable in an loop. That can be shortened to a single letter starting from i.

- variableNamesLikeThis
- functionNamesLikeThis
- ClassNamesLikeThis
- methodNamesLikeThis
- ConstantsLikeThis

Private properties and methods of objects begin with an underscore _.

## Literals

### Objects

- Object should always be created by `{}` and not `new Object()`.
- When creating an empty Object, use `{}` without spaces.
- When creating an Object with keys, 
   - There should be a single space after the opening bracket.
   - There should be a single space before the closing bracket.
   - Keys should be written without quotes. The exception is when it is necessary.
   - The last value shouldn't be trailed with a comma.
   - The comma shouldn't start a new line. It should always trail the previous value.

good:

    var obj = { A: 1, b: 2, C: 3 };

    var obj = {
        A: 1, 
        b: 2, 
        C: 3 
    };

poor:

    var obj = {A:1,b:2,C:3};

    var obj = {A:1, b:2, C:3};

    var obj = {A : 1, b : 2, C : 3};

    var obj = { "A" : 1, "b" : 2, "C" : 3 };

    var obj = { A : 1, b : 2, C : 3 };

    var obj = { A :1, b :2, C :3 };

    var obj = { A : 1 , b : 2 , C : 3 };

    var obj = {
        A : 1, 
        b : 2, 
        C : 3, 
    };


    var obj = {
        A : 1 
      , b : 2
      , C : 3 
    };

### Arrays

- Arrays should always be created by `[]` and not `new Array()`.
- When creating an empty Array, use `[]` without spaces.
- When creating an Array with values, 
   - There should be a single space after the opening bracket.
   - There should be a single space before the closing bracket.
   - The comma should have no space before and 1 space behind itself.
   - The last value shouldn't be trailed with a comma.
   - The comma shouldn't start a new line. It should always trail the previous value.

good:

    var arr = [ 1, 2, 3 ];

    var arr = [
        1, 
        2, 
        3 
    ];

poor:

    var arr = [1,2,3];

    var arr = [1, 2, 3];

    var arr = [ 1 , 2 , 3 ];

    var arr = [
        1, 
        2, 
        3,
    ];

    var arr = [
        1
      , 2
      , 3 
    ];

### Strings

Strings are written using single quotes:

good:

    var  lyrics  =  'Never gonna Give you up, Never gonna Let you down' ;


### Semicolon

Semicolon are always placed.

## Blocks

- The opening brackets should be followed by 1 empty line.
- The closing brackets should be behind 1 empty line.

good:

    if ( a === 0 ) {

       // this is good
       return true;

    }

poor:

    if ( a === 0 ) {
        // this is bad: missing empty line after '{' 
        return true;

    }

    if ( a === 0 ) {

        // this is bad: missing empty line before '}'
        return true;
    }

    if ( a === 0 ){

       // this is bad: no space before '{'
       return true;

    }


## Conditional instructions

### if statement

- The if statement should always contain a block unless there is a simple instructions.
- If there is an else statement, it should be on the same line as the closing bracket of the block.
- Assignment should not be used in a test.

good:

    if ( test ) { 

        // ... 

    } else { 

        // ... 

    }


   if ( !test ) return 0;


### switch

- Every case should have a break statement, except for the default case or when returning a value.
- Assignment should not be used in a test.

good:

    switch ( value ) { 

        case 1 : 

            // ... 
            break ;

        case 2 : 

            // ... 
            break ;

        default : 

            // ... 
            // no break keyword on the last case 

    }

## Cycles

### for

- Don't use foreach loops in critical parts.
- Don't use for in loops on arrays.

## Operators

### with

Operator `with` not used.

### The equality operator

Always use strict equality `===` (inequality `!==` ).

### eval

Avoid using eval. To parse json, use JSON.parse.

### undefined

Check the value through a strict comparison.

Good:

    x === undefined;
Poor:

    / / In modern browsers already defined immutable undefined. 
    var undefined; 
    x === undefined;

    typeof x === 'undefined'

    x === void 0

# GLSL CodeStyle

Check code sample: 
```cpp
vec4 encodeRGBM(const in vec3 col, const in float range) {
    if(range <= 0.0) {
        return vec4(col, 1.0);
    }
    vec4 rgbm;
    vec3 color = col / range;
    rgbm.a = clamp( max( max( color.r, color.g ), max( color.b, 1e-6 ) ), 0.0, 1.0 );
    rgbm.a = ceil( rgbm.a * 255.0 ) / 255.0;
    rgbm.rgb = color / rgbm.a;
    return rgbm;
}
```
