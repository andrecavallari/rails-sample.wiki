# Find a letter sequence in a word

Given a word, write an algorithm that returns the sequence of a specific character that appears the most in sequence. If there are many sequences like that, return the first longest sequence.

**Examples:**
- Given the input `"Pressuuuuuure"` the output is `"uuuuuu"`
- Given the input `"Pressuure"` the output is `"ss"`
- Given the input `"Boat"` the output is `"B"`
- Given the input `"A hot  dog"` the output is `"  "` (2 spaces!)

Code can be found [here](https://github.com/andrecavallari/rails-sample/blob/master/app/lib/str_utils.rb#L5)
and spec can be found [here](https://github.com/andrecavallari/rails-sample/blob/master/spec/lib/str_utils_spec.rb#L4)

# Find last word length in a phrase

Given a string s consists of some words separated by some number of spaces, return the length of the last word in the string. A word is a maximal substring consisting of non-space characters only.

**Examples:**
- Given the input `s = "Hello World"` the output is `5`
- Given the input `s = " fly me   to   the moon   "` the output is `4`
- Given the input `s = "luffy is still joyboy"` the output is `6`

Code can be found [here](https://github.com/andrecavallari/rails-sample/blob/master/app/lib/str_utils.rb#L9)
and spec can be found [here](https://github.com/andrecavallari/rails-sample/blob/master/spec/lib/str_utils_spec.rb#L38)

# Find symetric differences between two arrays
Given two arrays of integers (lengths n and m), find the symmetric difference between them. Items are unique within a single array.

**Example:** Given the set `[1, 2, 3]` and the set `[3, 4]` the output would be `[1, 2, 4]`

Code can be found [here](https://github.com/andrecavallari/rails-sample/blob/master/app/lib/array_utils.rb#L5)
and spec can be found [here](https://github.com/andrecavallari/rails-sample/blob/master/spec/lib/array_utils_spec.rb#L4)