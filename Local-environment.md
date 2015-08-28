``` ruby
env = ROM::Environment.new
env.use :auto_registration
env.setup(:sql, DB_URI)
MyPersistence.load(env) # this calls `env.register_relation(MyPersistence::SomeRelation)` etc.
rom = env.finalize.container
```

Alternatively, note that `#setup` can take a block and return a finalized environment. This makes very explicit that registration can only happen during the limited opening it documents. The following example does not use auto-registration.

```ruby
      env = ROM::Environment.new
      rom = env.setup(:sql, database_url) do
        self.register_relation(OneOfMyRelations)
        self.register_relation(AnotherOfMyRelations)
        self.register_command(User::CreateCommand)
        self.register_mapper(User::UserMapper)
      end
```

