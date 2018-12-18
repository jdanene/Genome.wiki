# Regex and Logical Rules 
**Disjunctions: logical or []**
* [wW]oodchuck => Woodchuck, woodchuck
* [1234567890] => matches any digits. <br/>

This is annoying to have to spell out so there is a thing called ... <br/>
**Ranges**
* [A-Z] -> any capital alpha character
* [a-z] -> any lower case alpha character
* [0-9] -> any numeric character

**Disjunctions redux:** _the pipe, |, is useful for longer strings_
* groundhog|woodchuck -> {groundhog, woodchuck}
* a|b|c ->  [abc]
* [gG]rounding|[Ww]oodchuck

**Negation**
* [^0-9] =>![neg] {1 or 2 or ... or 8 or 9 or 0} => { ![neg] 1 and ![neg] 2 and ... and ... ![neg]  8 and ![neg]  9 and ![neg]  0} => No digit character
* [^e^] => no "e" and no carat symbol

[neg]: http://chart.apis.google.com/chart?cht=tx&chl=\neg
**Special Characters**
* ? : A question mark right before a letter makes the letter optional
    * colou?r => {color, colour}
* \* : A star mark right before a letter matches zero or more consecutive sequences of that letter
    * oo*h! => { oh, ooh, oooh, ...}
* + :  A plus mark right before a letter matches 1 or more consecutive sequences of that letter
    * o+h!=> { oh, ooh, oooh, ...}
* . : A dot matches any character
    * beg.n => {begun, began, begwn, ...}
* ^ : A carat outside of the disjunction squares [] matches the beginning of a line
    * ^[A-Z] of `Chicago Illinois` matches the "C"
* $ : Dollar sign matches character at the end of line. 
    * .$ of `Chicago Illinois` matches the "S"