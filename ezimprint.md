# ezimprint - generator
This generator ejects all files needed to edit the imprint from the engine to your application.

```
rails generate ez_on_rails:ezimprint
```

## The following steps are executed by the generator
### 1. Copy the controller
* The controller holding the action to show the imprint is located in __app/controllers/imprint_controller.rb__

### 2. Copy the view
* The view showing the imprint is located in __app/views/imprint__

### 3. Copy the locales
* The i18n locale files are located in __config/locales/imprint.en.yml__ and __config/locales/imprint.de.yml__