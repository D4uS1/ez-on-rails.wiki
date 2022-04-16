# ezdash - generator
If your application is modularized using namespaces you can use this generator to create dashbords holding tiles with links to the actions in those namepsaces of your application.

```
rails generate ez_on_rails:ezdash Managemet
```

This will provide a dashboard that is accessible over __https://your-application.com/management/dashboard__.
The dashboard holds tiles having links to actions or resources that were found in the __management__ namespace.

The dashboards is rendered using a dash info method given in the generated helper file.

The concept of using dashboards is explained on the [dashboard concept page](https://github.com/D4uS1/ez-on-rails/wiki/Dashboards). There you can read about the possibility to change the behavior and appearance of the dashboards.

The generated dashboard is per default only accessible for super admins. This is because the generator appends the restriction to the __db/seeds.rb__ file. To change this behavior have a look at the [permission system concept](https://github.com/D4uS1/ez-on-rails/wiki/Permission-System) and change the generated restriction in the seeds to your needs.

## Options
The only parameter you must pass is the name of the namespace. 

## The following steps are executed by the generator
### 1. Create the controller
* The controller is located in __app/controllers/<namespace>/dashboard_controller.rb__

### 2. Create the view
* The view is located in __app/views/<namespace>/dashboard/index.html.slim__
* The view is written using [slim](http://slim-lang.com/)

### 3. Create the helper
* The helper holding the dash info to customize the dashboard is located in __app/helpers/<namespace>/dashboard_helper.rb__

### 4. Create the locale files
* The files to use the i18n translations are located in the __config/locales__ directory.

### 5. Create specs
* The spec to test your dashboard is located in __spec/requests/<namespace>/dashboard_spec.rb__

### 6. Add access restriction to seeds
* Appends the default restriction to be only able to use the dashboard as super admin to the __db/seeds.rb__ file

### 7. Create route
* Appeds the route to acces the dashboard to the __config/routes.rb__ file


