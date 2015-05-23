Welcome to the unit_test_logic wiki!

This unit test library is like other unit test libraries with one different characteristics. It has an interesting syntax that is like standard streaming objects such as cout or cerr.

Here is a quick code snipet:

```c++
#include "stdafx.h"
#include "unit_test_logic.hpp"
using namespace unit_test_logic_ns;
int main( int, const char ** )
{
    fixture f;
    f.test_case( "Boolean test", []
    {
        test_true( true );
        test_true( 2 <= 3 );
        test_false( false );
    } );
    f.test_case( "Equality test; simple", []
    {
        test( logic( 0 ) == 0 );
        test( logic( 3 ) == 3 );
        test( logic( 0 ) == 0.f, "Forwarding different types except bool" );
    } );
    f.test_case( "Inequality test; simple", []
    {
        test( logic( 0 ) != 1 );
        test( logic( 0 ) != 1.f, "Forwarding different types except bool" );
        test( ( logic( 0 ) != 1 ) != 2, "0 != 1 && 0 != 2" );
    } );
    f.test_case( "Compare '>' test; simple", []
    {
        test( logic( 3 ) > 2 );
        test( logic( 3 ) > 2 > 1 );
    } );
    return f.failed_count();
}
```

The code above shows four keywords: test_true(), test_false(), test() and logic().
test_tru()e expects a boolean value, true, as the input argument.
test_false() expects a boolean value, false, as the input argument.
test expects() a logic_stream object that can be generated from a function, logic().

"logic( 3 ) > 2 > 1" means "3 > 2 && 3 > 1".

Take a look at the source code, test_0.cpp. It is meant to be descriptive and readible.