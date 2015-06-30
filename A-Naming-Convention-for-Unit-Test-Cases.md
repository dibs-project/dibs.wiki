A common challenge for software projects is to find meaningful, compact and consistent names for
unit test case methods, which help developers to quickly get an idea what a test is about.

A set of test cases check some feature under different conditions, namely different input and
application state.

A useful form for a description of a value/state is outlined in
[A Naming Convention for Error Codes](A-Naming-Convention-for-Error-Codes). With that, a compact name for a test case can be given
as

    test_<feature>_<subject>_<description>

and can be read as the sentence:

    "Test <feature> with <subject> which (is/are/has/have) <description>!"

For example, let's assume we have some `Cat` that can `meow(volume)`. Some useful test cases for
`meow()` could then be:

    test_meow ("Test meow!")
    test_meow_volume_negative ("Test meow with volume which is negative!")
    test_meow_cat_hungry ("Test meow with cat which is hungry!")

In most cases, `feature` should correspond to the name of the method that is tested.

Note that use of underscores here is arbitrary. The concept should be applied to the language / code convention of choice. For example a camel case style test case could be `testMeowVolumeNegative`.