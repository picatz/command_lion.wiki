Welcome to the `command_lion` wiki!

# What is Command Lion?
Command Lion is a command-line application framework. Built ontop of the Ruby programming language, Command Lion provides a simple DSL ( domain specific language ) for building your application.

## Installation
Command Lion is distributed as a Ruby gem. So, if you have Ruby installed, you should be able to install it with the following command:

```shell
$ gem install command_lion
```

## Hello World
To show how to build an application with Command Lion, let's build a "Hello World" CLI app.

##### Requiring the Gem
To get started, we will need to require the `command_lion` gem:
```ruby
require 'command_lion'
```
##### Building an App
Now, we just want our application to run when the file is run, so we'll wrap everything in a `.run` block:
```ruby
# required gems

CommandLion::Application.run do
  # the following code
end
```
##### Adding Metadata
An application often has some metadata associated with it to provide some version control and provide some context for the application.
```ruby
# this is wrapped in the previously mentioned CommandLion::Application.run block
name "Rainbow Hello"
version "1.0.0"
description "A typical, contrived example application."
```
##### Adding a Command
Our application needs a command in order to be useful, so let's add a simple hello command that accepts a string and also has a default string in case the user doesn't provide one.
```ruby
# this is wrapped in the previously mentioned CommandLion::Application.run block
command :hello do
  flags do
    short "h"
    long  "hello"
  end
  type :string
  default "world"
  action do
    puts "Hello #{argument}!"
  end
end
```
#### Adding an Option to a Command
Sometimes a command may have a sub command to do a little extra bit of magic.
```ruby
command :hello do
  # previous code
  option :rainbow do
    flag "--rainbow"
    action do
      require "lolize/auto"
    end
  end
end
```
### All Together
Everything together would look something like this:
```ruby
require 'command_lion'

CommandLion::App.run do
  name "Rainbow Hello"
  version "1.0.0"
  description "A typical, contrived example application."

  command :hello do
    description "A simple command to say hello!"
    type :string
    flag "hello"
    default "world"
    action do
      puts "Hello #{argument}!"
    end
    
    option :rainbow do
      description "STDOUT is much prettier with rainbows!"
      flag "--rainbow"		
      action do
        require 'lolize/auto'
      end
    end
  end
end
```
## Running the App
If you had the previous code in a `application.rb` ( or whatever file name ) then you could run it with ruby:
```shell
> ruby application.rb
```