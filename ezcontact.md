# ezcontact - generator
This generator ejects all files needed to edit the contact from the engine to your application.

```
rails generate ez_on_rails:ezcontact
```

## The following steps are executed by the generator
### 1. Copy the controller
* The controller holding the action to show the imprint is located in __app/controllers/contact_form_controller.rb__

### 2. Copy the model
* The model holding the data of the form is located in __app/models/contact_form.rb__
* Since this is an active model, you are able to use many awesome features of the rails models, like validations, without the need to persist it to the database

### 3. Copy the helper
* The helper holding the render info of the contact form is located in __app/helpers/contact_form_helper.rb__
* If you are not conform with the render info, ee the [render info concept page](https://github.com/D4uS1/ez-on-rails/wiki/Render-Info) to see the configuration pssibilities

### 4. Copy the mailer
* The mailer is located in __app/mailers/contact_form_mailer.rb__

### 5. Copy the view
* The view showing the contact form is located in __app/views/contact_form__
* The views showing the mails are located in __pp/views/contact_form_mailer/__
  * There are mails for the admins to get the message and mails for the user to get an confirmation that the message was send
  * All messages are available in text and html format
  * All messages are available in the languages that are already used by i18n in your application

### 6. Copy the specs
* The specs to test the contact form are located in __spec/requests/contact_form_spec.rb__

### 7. Copy the locales
* The i18n locale files are located in __config/locales/contact_form.en.ym__ and __config/locales/contact_form.de.ym__