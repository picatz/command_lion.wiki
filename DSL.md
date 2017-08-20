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
