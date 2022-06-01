# Dashboards   
Ez-on-rails has the ability to provide dashboards having stylable and clickable tiles with target links.

Dashboards are meant to be used in namespaces holding links to its controller actions. In combination with the [navigation bar](https://github.com/D4uS1/ez-on-rails/wiki/Navigation), this provides a comprehensible ability to navigate through the application.
But you must not use dashboards for namespaces. You can also use them to provide links anywhere to your application or outside your application.

Dashboards tiles can be categorized. Each category will be rendered as expandable html details view.

The dashboards use the same principles like the forms using [render info](https://github.com/D4uS1/ez-on-rails/wiki/Render-Info). They are rendered using partials and can be configured using a __dash_info__ that is located in a helper file. 

You can create dashboards of namespaces using the [ezdev generator](https://github.com/D4uS1/ez-on-rails/wiki/ezdev) or create it yourself manually. If you want to use the generator the generator, you just have to call it and pass the target namespace.

```
rails generate ez_on_rails:ezdash Content
```

Note that the generator adds a restriction to access the page to the __db/seeds.rb__ file. You can remove the generated entry to make your dashboard public or change the assigned groups to restrict the access to the target group. See the [permission system page](https://github.com/D4uS1/ez-on-rails/wiki/Permission-System) for more details about the permission system.

If you want to create it manually have a look at [this section](## Create a dashboard manually). 
If you want to change the tiles, its categories or appearance, have a look at the [dash info section](## Dash info).

If you want to change the partial that renders the dashboard, you have to eject the views using the [ezviews generator](https://github.com/D4uS1/ez-on-rails/wiki/ezviews) and change the file __views/ez_on_rails/shared/_dashboard.html.slim__

## Dash info
The dash info tells the dashboard what categories and tiles should be rendered.
It is located in a helper file for your dashboard, eg. _app/helpers/content/dashboard.rb_.

The file contains a method that returns the dash info, eg.:
```
def dash_info_admin
  [ 
    {
      tiles: [
        {
          label: Article.model_name.human(count: 2),
          background_color: '#FFA07A',
          text_color: '#000000',
          text: t(:articles_description),
          icon: 'newspaper',
          controller: 'content/articles',
          action: 'index'
        },
        {
          label: Magazine.model_name.human(count: 2),
          background_color: '#4682B4',
          text_color: '#FFFFFF',
          text: t(:magazines_description),
          image: 'magazines.png',
          link: 'https://some-external.url'
          controller: 'content/magazines',
          action: 'index'
        },
        ...
      ]
    },
    {
      label: 'Metainformation',
      tiles: [
        {
          label: Tag.model_name.human(count: 2),
          background_color: '#CD5C5C',
          text_color: '#FFFFFF',
          text: t(:tags_description),
          image: 'tags.png',
          controller: 'content/tags',
          action: 'index',
          footer: t(:tags_footer_description),
        },
        ...
      ]
    }
    ...
  ]
end
```

The array returned by the method defines the categories.
Each category can have a __label__ and __tiles__.
If the category has a label, it is rendered as foldable html details view. If the label is not passed, the tiles will be directly rendered without a surrounding category.

The tiles option is expected to be an array of tile information. Every tile can have the following options:

* __label__: The title of the tile that that is shown as large text on the tile.
* __background_color__: The background color of the tile. It is directly passed as css property, hence it can either be a css color name (like red, blue, ...) or a hexadezimal code.
* __text_color__: The text color. This should be something having contrast to the background color. Like the background color, it is directly passed as css property. Use a hex code or css color name to define it.
* __text__: A small summary text that is shown on the tile beyond the label.
* __image__: The path to an image that is shown on the tile. Needs to be a path the rails asset pipeline can handle.
* __icon__: The name of an icon that is displayed on the tile. This uses [font-awesome icons](https://fontawesome.com/icons). You only need to pass the name of the icon.
* __link__: A static link to the target that is called if the user clicks the tile.
* __controller__: A controller containing the action that is called if the user clicks the tile.
* __action__: The action of the controller that is called if the user clicks the tile.
* __footer__: A text shown beyond the tile. Can be used for detailed descriptions.

Every option is optional and only rendered if it is passed.

## Create a dashboard manually
If you want to create a dashboard without the generator, you have to create a route, controller, helper and view, as usual.

The route located in _config/routes.rb_ is a default rails route, nothing special:
```
...
namespace :content do 
 get 'dashboard', to: 'dashboard#index'
end
```

The controller should inherit from __EzOnRails::ApplicationController__.
This is necessary to provide the necessary helpers, permission system and layout. 
You can pass a title by overriding the default __set_title__ method. You can also create a __sub_title__ in the action itself. Both are rendered on the top of the page.
The following example is namespaced, hence it should be located in __app/controllers/content/dashboard_controller.rb__.

```
class Content::DashboardController < EzOnRails::ApplicationController
  # GET content/dashboard
  def index
    @subtitle = t(:content_dashboard_subtitle)
  end

  protected

  # See description of set_title in ApplicationController.
  def set_title
    @title = t(:content_title)
  end
end
```

The hexample elper file having the dash info that provides the information what tiles should be rendered should be located in __app/helpers/content/dashboard_helper.rb__. Have a look at the [dash info section](## Dash info) to see what the dash info should return.

```
module Content::DashboardHelper
  module_function

  def dash_info_content
    ...
  end
end
```

The view file should be in this case located in __app/views/content/dashboard/index.html.slim__ and should have the following content:

```
= render partial: 'ez_on_rails/shared/dashboard', locals: {\
    dash_info: dash_info_content,
    borderless: true\
  }
```

The __borderless__ property here indicates that the tiles should have no borders.

Thats it, now you should see the dashboard by calling your created routed. 
