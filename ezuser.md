# ezuser - generator
This generator ejects everything related to the user. 
This generator can be used if you want to customize the user model, e.g. to add more fields, validators or hooks to the user.

```
rails generate ez_on_rails:ezuser
```

We recommend to highlight your changes to be able to apply updates from ez-on-rails.

## The following steps are executed by the generator
### 1. Copy the controllers
* The user controllers for the administration are are located in __app/controllers/users__
  * Note that this are the __(devise)[https://github.com/heartcombo/devise]__ controllers with some adjustments
* The user controller for the api is located in __app/controllers/api/users_controller.rb__

### 2. Copy the helper
* The helper is located in __app/helpers/users_helper.rb__
* The helper contains the render info method for the user management views like registration, login etc.

### 3. Copy the views
* The html views for the user management are located in __app/views/users__
* The json views for the api are located in __app/views/api/users__

### 4. Copy the model
* The user model is located in __app/models/user.rb__

### 5. Copy locale files
* The locales for the custom user actions are located in __config/locales/users__
* The locales related to devise for user management are located in __config/locales/devise.de.yml__ and __config/locales/devise.en.yml__

### 6. Copy the specs
* The model spec to test the active record user model is located in __spec/models/user_spec.rb__
* The request specs to test the user related actions is located in __spec/requests/users__
* The request spec to test the user related api actions is located in __spec/requests/api/users_spec.rb__