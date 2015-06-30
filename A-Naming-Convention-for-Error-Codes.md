A common design challenge for libraries and APIs is to find meaningful, compact and consistent error
codes, which help ease error handling for users.

A good error code should give a precise description of the problem, which is either invalid input or
application state (otherwise everything would work as expected, right?).

A compact description of a value/state can be given as

    <subject>_<description>

and can be read as the sentence:

    "The <subject> (is/are/has/have) <description>."

For example, let's assume we have some `Cat` that can `meow(volume, mood)`. If `meow()` fails,
possible error codes could be:

    volume_negative ("The volume is negative.")
    cat_hungry ("The cat is hungry.")
    cat_already_meowed ("The cat already meowed.")

In most cases, `subject` should correspond to the name of an argument (for input) or to the name of the object that is operrated on (for state).

It may seem more intuitive to use the reverse form (e.g. `negative_volume`), but this isn't good to
read in all cases (consider for example `already_meowed_cat`). This convention is compatible with
error codes often seen in the wild, for example `page_not_found`.

Additionally, if a value/state must be described depending on another value/state, include the word
`for`:

    volume_too_high_for_mood_soft ("The volume is too high for mood which is soft.")
    volume_too_high_for_cat_already_meowed ("The volume is too high for cat which already meowed.")
