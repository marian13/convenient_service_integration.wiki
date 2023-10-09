## ID (of the issue): CSI-1 (already activated stringio)

**What (is the issue)?**

```
root@25a32b464ece:/app/rails_5.2/app# bundle exec bundle exec rails generate rspec:install
/usr/local/lib/ruby/2.7.0/bundler/runtime.rb:312:in `check_for_activated_spec!': You have already activated stringio 3.0.8, but your Gemfile requires stringio 0.1.4. Prepending `bundle exec` to your command may solve this. (Gem::LoadError)
        from /usr/local/lib/ruby/2.7.0/bundler/runtime.rb:31:in `block in setup'
        from /usr/local/lib/ruby/2.7.0/bundler/spec_set.rb:147:in `each'
        from /usr/local/lib/ruby/2.7.0/bundler/spec_set.rb:147:in `each'
        from /usr/local/lib/ruby/2.7.0/bundler/runtime.rb:26:in `map'
        from /usr/local/lib/ruby/2.7.0/bundler/runtime.rb:26:in `setup'
        from /usr/local/lib/ruby/2.7.0/bundler.rb:149:in `setup'
        from /usr/local/lib/ruby/2.7.0/bundler/setup.rb:10:in `block in <top (required)>'
        from /usr/local/lib/ruby/2.7.0/bundler/ui/shell.rb:136:in `with_level'
        from /usr/local/lib/ruby/2.7.0/bundler/ui/shell.rb:88:in `silence'
        from /usr/local/lib/ruby/2.7.0/bundler/setup.rb:10:in `<top (required)>'
        from /usr/local/lib/ruby/2.7.0/rubygems/core_ext/kernel_require.rb:83:in `require'
        from /usr/local/lib/ruby/2.7.0/rubygems/core_ext/kernel_require.rb:83:in `require'
        from /usr/local/bundle/gems/spring-2.1.1/lib/spring/commands.rb:33:in `<module:Spring>'
        from /usr/local/bundle/gems/spring-2.1.1/lib/spring/commands.rb:4:in `<top (required)>'
        from /usr/local/lib/ruby/2.7.0/rubygems/core_ext/kernel_require.rb:83:in `require'
        from /usr/local/lib/ruby/2.7.0/rubygems/core_ext/kernel_require.rb:83:in `require'
        from /usr/local/bundle/gems/spring-2.1.1/lib/spring/application.rb:87:in `preload'
        from /usr/local/bundle/gems/spring-2.1.1/lib/spring/application.rb:157:in `serve'
        from /usr/local/bundle/gems/spring-2.1.1/lib/spring/application.rb:145:in `block in run'
        from /usr/local/bundle/gems/spring-2.1.1/lib/spring/application.rb:139:in `loop'
        from /usr/local/bundle/gems/spring-2.1.1/lib/spring/application.rb:139:in `run'
        from /usr/local/bundle/gems/spring-2.1.1/lib/spring/application/boot.rb:19:in `<top (required)>'
        from /usr/local/lib/ruby/2.7.0/rubygems/core_ext/kernel_require.rb:83:in `require'
        from /usr/local/lib/ruby/2.7.0/rubygems/core_ext/kernel_require.rb:83:in `require'
        from -e:1:in `<main>'
root@25a32b464ece:/app/rails_5.2/app#
```

<img width="960" alt="Screenshot 2023-10-10 at 02 02 33" src="https://github.com/marian13/convenient_service_integration/assets/22632866/0fd4b41f-e717-4fcd-8323-51c5371e7142">

**When (does it happen)?**

When executing `bundle exec` commands from Rails 5.2/6.0 apps using Ruby 2.7.

**How (to resolve it)?**

Run a command like the following:
```bash
gem uninstall stringio
```

<img width="960" alt="Screenshot 2023-10-10 at 02 09 21" src="https://github.com/marian13/convenient_service_integration/assets/22632866/a6126e43-449a-42fa-8895-2bc217ee1662">


**Sources (that helped to resolve the issue)?**

- [Ruby on Rails error: superclass mismatch for class StringIO (TypeError)](https://stackoverflow.com/questions/70026904/ruby-on-rails-error-superclass-mismatch-for-class-stringio-typeerror)](https://stackoverflow.com/a/73228547/12201472)

- [StringIO in Passenger Issue Gem-Based ](https://github.com/rubygems/rubygems/issues/5108)
