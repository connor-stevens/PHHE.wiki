# Units

An alternative suggestion for the unit Idea is a tag system for types. Essentially the Units are evaluated and checked for correctness independent of the actual types.

# Project Build / Entry

I'm not certain about doing a client-server model with different start points. I'm not sold on this example syntax but it gets the idea across.


`declare ConsoleIO console`

`fun test{console}() {`

  `console.print "hello world"`

`}`

`bind console main test`


And then in the project build file would look something like this:


`[project.program]`

`IOMonads = console`

`target = llvm`


to compile into a simple hello world program, but if you want a web server with a console you might have:


`declare ConsoleIO console`

`declare WebIO webpage`

`declare State text`

`fun read{console, textToPrint}() {`

  `while true {`

    `textToPrint.update console.readln`

  `}`

`}`

`fun display{webpage, text}() {`

  `webpage.print ("<p>" + textToPrint.get "<\p>")`

`}`

`fun refresh{webpage, text}() {`

  `webpage.DOM.clear`

  `webpage.print ("<p>" + textToPrint.get "<\p>")`

`}`

`bind webpage main display`

`bind console main read`

`bind text update refresh`

The project build file would look like this:


`[project.server]`

`IOMonads = console, text`

`target = llvm`

`[project.client]`

`IOMonads = webpage`

`target = wasm`

`link = server : 'https'`


So instead of having a specific entry point for each program produced, we have entry points for all the different IO monads that are used. We then bind functions to events to have them execute and declare which IO monads are used in the process. We have each build target declaring which Monads are theirs and how they link to the other programs. So the code itself isn't required to know where the code is executing. That's dealt with in the build file which needs to check all the bindings have some way to access all the monads that are required for each function.