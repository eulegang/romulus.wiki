Selectors are the way to conditionally execute statements as well as extract variables from a line

## Life Cycle Selectors

`^` matches the beginning of a text stream

`$` matches the end of a text stream

These selectors do not extract any variables, nor is there a line of text to extract from.

example `^ print "Begin"` will print "Begin" at the beginning of the stream

These selectors are only valid on top level statements (they may not be nested under other selectors)

## Index Selectors

Any positive integer can be used to match the nth line of the stream

These selectors do not extract any variables

example `50 quit` will stop processing lines at line 50

you can still process the fifth line with statements before that quit statement

## Regex Selectors

A regex selector will process the line only if the line matches the regex

These selectors will extract variables the regex contains named capture groups.

example `/thing/ print _` will print all lines that contain the string "thing"

example `/export (?P<var>[^=]+)=(?P<val>.*)/ print "set -x ${var} ${val}"` will turn bash environmental variable 
setting syntax into fish environmental variable setting syntax

## Range Selectors

Selectors maybe joined together via a comma to define a range of lines for which sub-statements will be executed.
This range is start inclusive and end exclusive.

Only supports Life Cycle, Index, and Regex Selectors

This selector can extract variables out of the start selector (if the start selector supports it) and keeps those variables until the end of the range.

example `/{/, /}/ print _` prints the line containing "{" and all other lines up until a line containing "}"

## Pattern Selector

Romulus may be started with a separator.  By default this separator is whitespace.

A pattern selector attempts to match the line split into parts and each position.

Valid patterns include String literals, Regex Literals, Variables.

A Pattern Selector extracts all the variables from itself and Regex patterns named capture groups

example `['<none>', _, id] exec "docker rmi ${id}"` will remove dangling images if `docker images` is piped into it.