# ezdev - generator

This generator provides configuration files to develop your application without mess.
This includes files for CI/CD (currently only gitlab), testing or linting the application etc.

```
rails generate ez_on_rails:ezdev My-Application-Name
```

## The following steps are executed by the genrator
### 1. Copy configuration files
* The following files will be copied
  * .rspec
  * .rspec.gitlab-ci
  * .rubocop.yml
  * config/database.gitlab-ci.yml'
  * spec/support/capybara_config.rb
  * spec/support/capybara_config.rb.example
  * spec/support/capybara_config.rb.gitlab-ci
  * config/database.example.yml
  * config/database.yml
  * .gitlab-ci.yml

As you can see the generator places the necessary files to run the gitlab-ci, gives you a database.yml example file and adds some suggested rubocop config.

### 2. Inject dependencies into Gemfile
* The dependencies to run the tests and linter are injected

### 3. Inject gitignore data
* The files that should not be submitted are injected, this includes the database.yml etc., because you dont know in what environments your mates are developing ;)
