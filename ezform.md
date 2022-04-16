# ezform - generator
If you need some form without an active record that is persisted to the database you can call this generator.
This generator creates the controllers, helper, views and active model to be able to provide a form without need to persist data but also with the ability to use many rails features like validators etc..

```
rails generate ez_on_rails:ezform IssueReport title:string description:string workaround_exists:boolean
```

As you can see this generator takes the same parameter like the rails default scaffold generators. 
The difference here is that no database migration will be generated.

The controller of the form gets the two actions __index__ and __submit__. Index is used to access the forms view and submit is the action that is executed to process the given data.

The view is generated the same way like (ezscaff)[https://github.com/D4uS1/ez-on-rails/wiki/ezscaff] generated records are. In the generated helper the render info is used to create the form.

For security purposes the access to the form will be restricted by default. This is accomplished by adding the necessary permissions to the __db/seeds.rb__ file. If you want your form to be accessible for public or other groups consider reading the [permission concept](https://github.com/D4uS1/ez-on-rails/wiki/Permission-System) and adjust the seeds.

## The following steps are executed by the generator
### 1. Create the active model
* The active model is located at __app/models/<your-endpoint-name>.rb__
* The model holds accessors for the attributes you passed to the generator
* You are able to use all active model features from rails here, including e.g. validations

### 2. Create the controller
* The controller is located at __app/controllers/<your-endpoint.name>_controller.rb__.
* The controller holds the index and submit actions

### 3. Create the helper
* The helper holding the render info to show the form is located in __app/helpers/<your-endpoint-name>_helper.rb__

### 4. Create the views
* The views are located in the __app/views/<your-endpoint-name/__ directory
* The views are html views written in (slim)[http://slim-lang.com/]
* The view that shows the form is called __index.html.slim__
* The view that shows the success page if the user submitted the form is called __success.html.slim__

### 5. Create locale files
* The files to provide i18n functionality to your form are located in the __config/locales/__ directory.

### 6. Create specs
* The specs to test your active model are located in __spec/models/<your-endpoint-name_spec.rb__
* The specs to test your form are located in __spec/requests/<your-endpoint-name_spec.rb__

### 7. Add access restrictions to seeds
* Appends the needed assignments to the seeds to restrict the access to the form

### 8. Generate routes
* Create the routes to view and submit the form and view the success page

