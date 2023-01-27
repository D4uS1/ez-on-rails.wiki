# ezapp - generator
This generator must be called once before using ez-on-rails to perform some necessary actions need by the engine.

Note that it is recommended to call this command only on new rails systems. 
This command was not yet tested on existing applications. It may overwrite or change existing configuration files. So be careful by using this on existing applications.

```
rails generate ez_on_rails:ezapp Name-of-my-new-Application
```

Tipp: After calling this generator you can also call [ezdev](https://github.com/D4uS1/ez-on-rails/wiki/ezdev) to get the necessary development configuration files without mess.

## The following steps are executed by the generator:

### 1. Call initial generators of dependencies
* Since this generator is expected to be called on new installations, it executes the initializing generators of needed dependencies
* For instance the generators __devise:install__ and __active_storage:install__ are called.

### 2. Generate migrations
* Necessary migrations needed by the engine are generated. Those are needed by the permission and / or authentication system.

### 3. Generate initial seeds
* A set of initial seeds are written in the file _db/seeds.rb_. Those include an initial user having the email __administrator@example.com__. The password the user gets is random generated. Feel free to change or use it.
* We recommend not to change the initial generated seeds except for the specified initial user.
* Only change the seeds if you know what you are doing and you already understood the concept of the [permission system](https://github.com/D4uS1/ez-on-rails/wiki/Permission-System)

### 4. Generate the navigation structure helper
* The file __app/helpers/ez_on_rails/menu_structure_helper.rb__ is generated.
* This file holds the information about the main navigation for your rails application.
* The [eznav generator](https://github.com/D4uS1/ez-on-rails/wiki/eznav) uses this file to generate the main menu automatically 
* To understand the basics of the navigation have a look at the [navigation concept page](https://github.com/D4uS1/ez-on-rails/wiki/navigation)

### 5. Generate layout files
* The files __app/helpers/ez_on_rails/layout_toggle_helper.rb__ and __app/helpers/ez_on_rails/layout_helper.rb__ are generated
* This files are used to change the appearance of your application
* Have a look at the [layout concept page](https://github.com/D4uS1/ez-on-rails/wiki/layout) to see the possible configurations

### 6. Generate config files
* Copies a set of initializer files
* Have a look at the [configuration page](https://github.com/D4uS1/ez-on-rails/wiki/configuration) for details
* Note that this step also injects and replaces some lines in existing configuration files, e.g. the devise initializer and the environment files

### 7. Generate routes
* A set of routes will be appended to the __config/routes.rb__ file.

### 8. Configure spec helper
* The file __spec/rails_helper.rb__ will be changed to load the supporting files to test ez-on-rails applications

### 9. Copy support files for testing applications
* Some files will be copied to the __spec/support__ directory including some helpers to test the application