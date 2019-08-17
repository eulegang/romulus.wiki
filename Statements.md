# Statements

Statements drive how the program behaves

## print

Prints the string it's given to the output stream

```
/^(?P<inter>[a-zA-Z0-9]+): /,/^[a-zA-Z0-9]+:/ {
        /inet (?P<ip>[0-9]{1,3}(\.[0-9]{1,3}){3})/ {
                print("${inter}: ${ip}")
        }
}
```

This example processes the output of `ifconfig` and only prints interfaces which have ip addresses

## quit

Stops processing input

```
/END/i quit
print _
```

This program prints until a line containing the string end (case insensitive)

## subst

Replaces the first occurence of a regex with a expression.

```
subst(/do/, "{")
subst(/end/, "}")
print _
```

This program replaces the first do and end of the string to { and } respectively

## gsubst

Replaces all occurances of a regex pattern match with an expression.

```
gsubst /(?P<word>[a-zA-Z]+)/, "\"${word}\"" print _
```

This program quotes every word that is passed to it.

## read

Reads a file with the given name.

```
read "notes.txt"
```

this program prints the contents of notes.txt to the output stream

## write

Writes the current line to a file

```
[image, tag, id] {
  subst /.*/, "${tag}: ${id}"
  write "${image}.txt'
}
```

This program processes the output of `docker images` and records each images tag and id in a file named after the image

## exec

Executes the a given command via the shell

```
['<none>', _, id] {
  exec "docker rmi ${id}"
}
```

This program processes the output of `docker images` and removes dangling images

