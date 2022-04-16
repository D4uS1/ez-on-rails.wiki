# ezviews - generator
This generator ejects the partials and layout used by ez-on-rails. This enables you to change the appearance of your application.

Please note that after you ejected the views, the updates for ez-on-rails related to the views will no longer take affect.

Please also adjust the views with care, because they are displaying things depending on the users permissions, especially in the administration area. Only eject the views if you know what you are doing and especially only if you understood the [permission system](https://github.com/D4uS1/ez-on-rails/wiki/Permission-System), the [layout](https://github.com/D4uS1/ez-on-rails/wiki/layout) and the [render info concep](https://github.com/D4uS1/ez-on-rails/wiki/Render-Info).

```
rails generate ez_on_rails:ezviews
```

## This generator executes the following steps
### 1. Copy the layout
* The layout files are copied to the __app/views/ez_on_rails/layouts__ directory

### 2. Copy the partial views
* The partials are copied to the directory __app/views/ez_on_rails/shared__