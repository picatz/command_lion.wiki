Command Lion has a DSL ( Domain Specific Language ) that is used to build your command-line applications. It provides several ways to describe and customize your application whilst providing clarity in what your application is doing by abstracting away the ugly stuff when building command-line applications and allowing you to focus on how to compose your app.

## App
The `App` class provides the starting point for building your application. This is where the majority of your application's code will probably take place -- though there's nothing stopping you from composing your application's code however you damn well please, so, ya' know. Do as you do fam.

* `name` is the keyword to put the name people would reference your application to in conversation.
* `usage` is the keyword to put the usage string for your app.
* `description` is the keyword to put the string explaining what the heck your app is doing being a thing.
* `version` is the keyword to put the string containing the version for your app. Feel free to use some really cool names for your version like "Butter Muffins" or "Extreme Panda Snakes" because those are just better to use.

##### Example

```ruby
CommandLion::App.run do 
  name "Example"
  usage "usage: lol what bro"
  description "This is just an example, really."
  version "Blue Eagle Fire with Popcorn 8300.2"
end
```

### Commands
Within your command-line application, you'll probably want to specify some commands users can use. We can index a command our application knows about with a given symbol like so:

```ruby
CommandLion::App.run do
  # previous code...

  command :example do
    # command code
  end
end
```

The code within command blocks allow you to work out the logic of your command. Let's use a simple example:

```ruby
CommandLion::App.run do
  # previous code...

  command :example do
    flag "-e"
    type :string
    default "something"
    description "An example command."
    action do
      puts argument
    end
  end
end
```

* `type` is the keyword to put the corresponding symbol to the type of command argument. If the type is omitted, the command will trigger if simply given.
* `default` is the keyword to place the corresponding default argument for your command. This is used as a fallback if the user hasn't provided any argument(s).
* `action` is the keyword to put the corresponding block that will be called when the command is given.

### Command Options
For a given command, there could be several options to customize that command's action:

```ruby
CommandLion::App.run do
  # previous code...

  command :example do
    flag "-e"
    type :string
    default "something"
    description "An example command."
    action do
      options[:example].argument.times do
        puts argument
      end
    end

    option :example do
      flag "--count"
      type :integer
      default 1
      description "How many times to print to the screen."
    end
  end
end
```

The `option` block is nearly identicle to the `command` block, other than the options for the commmand being indexed under the command whose block its in. This allow you to access the appropriate option like so: `options[:example]` which gives you access the Option class created for the `:example` option block. All the methods like `.argument` or `.arguments` or `.default` are available. 

Option blocks can also have `action` blocks like commands. This can be used for whatever you like such as error checking a given option. Like, maybe you want to make sure the given argument for an option meets the requirements for the application:

```ruby
CommandLion::App.run do
  # previous code...

  command :example do
    flag "-e"
    type :string
    default "something"
    description "An example command."
    action do
      options[:example].argument.times do
        puts argument
      end
    end

    option :example do
      flag "--count"
      type :integer
      default 1
      description "How many times to print to the screen."
      action do
        abort "Argument must be an integer greater than or equal to 1" unless argument >= 1
      end
    end
  end
end
```

Now, if the user were to supply an argument that is less than 1, the application will abort with a failed exit status:

```shell
$ ruby app.rb -e --count -1
Argument must be an integer greater than or equal to 1
```

