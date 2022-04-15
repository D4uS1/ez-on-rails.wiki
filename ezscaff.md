# ezscaff - generator
This generator provides a scaffold like the default rails scaffold generator do, including everything you need like the model, the controller, the views etc. The difference to the default rails scaffold generator is that the generated files are compatible with ez-on-rails views. You will get a scaffold that uses the permission system out of the box, uses the ez-on-rails partials to render its views and get a default render info helper that provides the partials with the necessary information to render all available views.

This generator also adds a default restriction with super admin access to manage the data on backend level. Additionaly it provides the i18n files and specs to test the permission and working models and controllers.

In short, if you use this generator you mostly do not have to do anything to get your model to work. The basics should work out of the box, including the administration backend view to manage your data. However, especially on using relations some additional work is needed. We recommend just to test your scaffold with the provided specs to see what you may need to adjust. 

```
rails generate ez_on_rails:ezscaff Article title:string content:string released:boolean --sharable true
```

After you did this, you will get a helper file including the render info method that is used by the ez-on-rails partials and controllers to do their work. Consider reading the [render info basics](https://github.com/D4uS1/ez-on-rails/wiki/Render-Info) to get the info what you can configure here out of the box. You should also read the [permission concept](https://github.com/D4uS1/ez-on-rails/wiki/Permission-System) to see what you have to do to restrict the access to your scaffold like you want.

If anything you need is not provided, feel free to open an issue or contact us and maybe if your idea is good, we will try to add it. You can also just create a pull request.

Also note that you are not limited to use ez-on-rails. The structure that is generated here provides you with the ability to use the default rails controllers, helpers, views, models etc.. Hence if anything does not work, you can also just work in rails like you are familar with. This is because ez-on-rails only uses the rails awesome engine structure that is fully customizable but convention over configuration. Everything you do in your application will overwrite the behavior of the engine.

## parameters 
The first parameters are the same like the default rails scaffold generator expects. Its the name of the resource, followed by the attributes and its types.
Additionally you can type the following argument:
* --sharable true
  * If this option is set to true your model will get the necessary relations to get the ability to be shared to other groups or users using the [permission system](https://github.com/D4uS1/ez-on-rails/wiki/Permission-System)
  * If this option is set to true the render info method located in the helper will be extended by the necessary attributes to manage the shared access in the administration views
  * The argument is optional and considered to be false as default

## The following steps are executed by this generator

