# Upgrading 1.0.0 => 2.0.0

There were a couple of breaking changes in 2.0.0 and API deprecations in rom-sql 0.8.0.

### No more MRI 2.0.0

We dropped support for MRI 2.0.0 as it caused too much friction in the development; however, if you're stuck on MRI 2.0.0 and would like to use rom-rb, please let us know, it'll be easy to add the support back.

### ROM.env is gone in rom 2.0.0

If you rely on global `ROM.env` it's time to stop, `rom-rails` still provides that but it's **gone** in `rom` core gem. Check out [rom-rails-skeleton](https://github.com/solnic/rom-rails-skeleton) which uses [dry-container](http://github.com/dry-rb/dry-container) to manage rom components. You may also want to see how this is done in a more advanced fashion in Icelab's [berg](https://github.com/icelab/berg) project if you'd like to see a non-rails example.

### Result from command graphs are no longer instances of Relation::Loaded in rom 2.0.0

If you use custom command graphs, you will notice that now they return either `Hash` or `Array<Hash>`, in 1.0.0 they returned `Relation::Loaded` which was an inconsistent behavior, that's why it was changed.

To upgrade, simply remove calls to `#one` or `#to_a` on results from command graphs, ie:

``` ruby
# in 1.0.0:
one_result_command_graph.call(data).one
many_result_command_graph.call(data).to_a

# in 2.0.0
one_result_command_graph.call(data)
many_result_command_graph.call(data)
```

### Command validator setting is deprecated in rom 2.0.0

If you use `validator` setting in custom command classes, please move this to the application layer and validate data prior sending them to command. We recommend using [dry-validation](http://github.com/dry-rb/dry-validation) and for complex form handling check out [reform](http://trailblazer.to/gems/reform).

### Command#change is deprecated in rom-sql 0.8.0

This feature is deprecated as we're moving to repository changesets instead. See [the user docs](http://rom-rb.org/learn/repositories/changesets) for more information

# Upgrading to 0.9.0

If you are using rom via rom-rails, rom-lotus or rom-roda - no need to change anything; however, if you are using rom standalone and handle setup process yourself, you need to enabled `auto_registration` plugin prior running the setup. This will ensure that components will be registered automatically just like before 0.9.0.

To enable `auto_registration` plugin simply run:

``` ruby
ROM.use :auto_registration

# your setup code
```

Make sure this is called just once.

If you prefer to register components manually, which is useful for cases where you want to encapsulate rom components in a shared library that shouldn't require setup process, you can skip enabling auto-registration and then in client code which uses rom components register them manually:

``` ruby
# let's say your lib provides this relation component
class SomeLib::Users < ROM::Relation[:some_adapter]
  dataset :users
end

# then client code which uses your lib can do this
rom = ROM::Environment.new

rom.setup(:some_adapter, some: :options)

rom.register_relation(SomeLib::Users)

container = env.finalize.env

container.relation(:users) # returns relation object
```