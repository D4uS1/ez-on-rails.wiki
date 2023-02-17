We recommend to install ez-on-rails only on new rails systems.
This gem was not yet tested on already existing systems. 

## 1. Insert the gem to the Gemfile
```
gem 'ez_on_rails',
    '>=0.8.0',
    git: 'https://github.com/D4uS1/ez-on-rails',
    glob: 'EzOnRails/ez_on_rails.gemspec',
    branch: 'main'
```

The __glob__ is needed here because  the ez-on-rails engine is located in the __EzOnRails__ subdirectory of the repository.
This is because using the dummy application to test the Engine did not work in the past due to some issues getting webpacker to work.
We decided to use a "surrounding" application to test the engine instead. 
We will try to get rid of this in the future.

Note, if you target the _main_ branch like in the example, you will be may have trouble on updates.
If you want to stay safe and get a fix version that is not anymore changed, you can target a version branch.
If the gem version changes and is expected to be finished, a new version branch will be created and will not be changed anymore.
The version branches start with "v" followed by the gems version number, e.g. "v0.8.0".

## 2. run bundle install...
...and get some coffee... especially if you are at the point where sassc installs...

## 3. Run the ezapp generator. 
If you use ez-on-rails the first time you can have a look at the [quickstart](https://github.com/D4uS1/ez-on-rails/wiki/quickstart) tutorial. Otherwise you can read the details of the ezapp generator [here](https://github.com/D4uS1/ez-on-rails/wiki/ezapp) .

## 4. Migrate and seed the database
This will create the necessary database tables to get the [permission system](https://github.com/D4uS1/ez-on-rails/wiki/Permission-System) to work. The seeds are provided with default access restrictions to the [adminisration area](https://github.com/D4uS1/ez-on-rails/wiki/Administration-Area)

```
rails db:migrate
rails db:seed
```
