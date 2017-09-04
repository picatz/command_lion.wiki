Command-line applications are generally built to have several commands which the application can run. Command Lion provides a DSL to build your application with as many commands as you like. Or as many commands as you have time for. Whichever comes first, I guess.

## Command DSL
Let's build a command that we'll build outside of an application. This way we can have a command that we can re-use for multiple applications. This will happen inside of a Command build block.

#### Command Build Block
```ruby
example = CommandLion::Command.build do
  # ...
end
```

### DSL Syntax
The Command DSL is very similar to the App DSL and exactly the same as the Option DSL.

### Index
Keyword | Description
--- |:---
**`index`** | A unique [symbol](http://rubylearning.com/satishtalim/ruby_symbols.html) that is used to index the command within an application's available commands.
##### Example
```ruby
CommandLion::Command.build do
  index :example
end
```
Index is usually not used within a `command` style block within an App, instead the index is set like this:
```ruby
CommandLion::App.build do
  command :example
    # ...
  end
end
```
When the `flag` or `flags` block/keyword is omitted, the index is used as a string for the command's flag.

***

### Description
Keyword | Description
--- |:---
**`description`** | Used to provide a way to provide some context for your application in the form of a string.
##### Example
While not required, a description is really nice to have for each and every command or option within your application.
```ruby
CommandLion::Command.build do
  description "This is a simple description for an example command."
end
```
***

### Type
Keyword | Description
--- |:---
**`type`** | Specify the type of argument(s) a command is expecting.
##### Example
Omitting this will simply check if the flag was given.
```ruby
CommandLion::Command.build do
  type :string
end
```
##### Available Types
Type Symbol | Description
--- |:---
**`:stdin`** | Will use the first line provided to STDIN.
**`:stdin_stream`** | Will stream lines provided to STDIN.
**`:stdin_string`** | Will use the first line, explicitly as a string provided to STDIN.
**`:stdin_strings`** | Will slurp up all the lines, explicitly as a strings, piped into STDIN as arguments.
**`:stdin_integer`** | Will use the first line, explicitly as a integer provided to STDIN.
**`:stdin_integers`** | Will slurp up all the lines, explicitly as a integers, piped into STDIN as arguments.
**`:stdin_bool`** | Will use the first line provided to STDIN, checking if it was `true` or `false`.
**`:string`** | Will use the first first argument, explicitly as a string, provided at the command-line.
**`:strings`** | Will use multiple arguments, explicitly as strings, provided at the command-line.
**`:integer`** | Will use the first first argument, explicitly as a integer, provided at the command-line.
**`:integers`** | Will use multiple arguments, explicitly as a integers, provided at the command-line.
**`:bool`** |  Will use the first first argument, checking if it was `true` or `false`, provided at the command-line.

***

### Delimiter
Keyword | Description
--- |:---
**`delimiter`** | When providing multiple arguments at the command-line, you can specify a custom delimiter to split up arguments when they're parsed by Command Lion. 
##### Example
If omitted, then the spaces between arguments will be used as the default delimiter.
```ruby
CommandLion::Command.build do
  delimiter "," # a comma is a typical custom delimiter choice
end
```

***

### Flag
Keyword | Description
--- |:---
**`flag`** | This keyword is used to specify one, specific flag to be used for the command.
##### Example
If omitted, then the command's `index` symbol will be used as a flag.
```ruby
CommandLion::Command.build do
  flag "--example"
end
```

***

### Flags
Block | Description
--- |:---
**`flags`** | This block is used to set the `short` and `long` flag options.

Within the `flags` block, you can use two keywords. If you'd like to, you can optionally ignore one for some reason.

Keyword | Description
--- |:---
**`short`** | This is used to set the short-form command-line flag.
**`long`** | This is used to set the long-form command-line flag.
##### Example
If omitted, then the command's `index` symbol will be used as a flag.
```ruby
CommandLion::Command.build do
  flags do
    short "-e"
    long  "--example"
  end
end
```

***

### Default
Keyword | Description
--- |:---
**`default`** | Optionally, you can set the default argument(s) for the command. 
##### Example
```ruby
CommandLion::Command.build do
  default "example"
end
```

***


### Action
Block | Description
--- |:---
**`action`** | The *action* of the command. This block is used to store the block of code that will run when the command is ran successfully at the command-line.
##### Example
```ruby
CommandLion::Command.build do
  action do
    puts "Hello world!"
  end
end
```

***


### Before
Block | Description
--- |:---
**`before`** | This block is used to store the block of code that will run before the `action` block. Useful for things like error checking.
##### Example
```ruby
CommandLion::Command.build do
  before do
    abort unless arguments.count >= 1
  end
end
```

***


### After
Block | Description
--- |:---
**`after`** | This block is used to store the block of code that will after the `action` block.
##### Example
```ruby
CommandLion::Command.build do
  after do
    abort unless options[:example].arguments.given?
  end
end
```

***


### Threaded 
Keyword | Description
--- |:---
**`threaded`** | If you want your command to run concurrently in it's own thread, potentially to interact with other commands, then you can use this keyword to indicate that you want this command to run in its own thread.
##### Example
```ruby
CommandLion::Command.build do
  threaded # yup, that's it
end
```

***



### Argument
Keyword | Description
--- |:---
**`argument`** | To access the representation of a single argument given to a command, then this keyword provides some syntax sugar to access it which is very useful within a `before`, `action`, and `after` block for a command.
##### Example
```ruby
CommandLion::Command.build do
  type :string
  default "world"
  action do
    puts "Hello #{argument!}"
  end
end
```

***


### Arguments
Keyword | Description
--- |:---
**`arguments`** | To access the representation of multiple arguments given to a command, then this keyword provides some syntax sugar to access those which is very useful within a `before`, `action`, and `after` block for a command.
##### Example
```ruby
CommandLion::Command.build do
  type :strings
  default ["world", "picatz", "dogs", "cats", "birds"]
  action do
    arguments.each do |argument|
      puts "Hello #{argument!}"
    end
  end
end
```

***