# Layout
The ez-on-rails [administration backend](https://github.com/D4uS1/ez-on-rails/wiki/Administration-Area) provides views to manage the data of your application and administrate it without the need to manipulate the database directly.

You have a large set of possibilities to create your own backend application here, by either changing the default layout appearance or using the [partials](https://github.com/D4uS1/ez-on-rails/wiki/Partials).

Every section of this pages describes how you can adjust the appearance of your page or what mechanics ez-on-rails provides to create your own custom pages.

## Titles and subtitles
The ez-on-rails layout renders a title and subtitle for every page, if it is given.
You can either set them as instance variables __@title__ and __@subtitle__ or can pass the variables directly to the partial _shared/title_.
 
Example for setting the title and subtitle using instance variables:
```
class ArticlesController < EzOnRails::ResourceController
  ...

  def publish
    @title = 'Articles'
    @subtitle = 'Publish the article.'
    ...
  end
end
```

Example for calling the partial and passing as instance variables from the view (in slim):
```
= render partial: 'shared/title', locals: {\
  title: 'Articles', 
  subtitle: 'Publish the article.'\
}
```

We recommend to use the same title for every action in the controller. This makes the user feel to be in some category of possible actions.
The _EzOnRails::ApplicationController_ provides a __set_title__ method that is called before every action. Every controller in ez-on-rails inherits from this controller. Hence, you can override the method to set the title without the need to copy and paste the code.

```
class ArticlesController < EzOnRails::ResourceController 
  ...

  def publish
    @subtitle = 'Publish the article'
    ...
  end

  def unpublish
    @subtitle = 'Unpublish the article'
    ...
  end
  
  protected
  
  def set_title
      @title = 'Articles'
  end
end
```

### Breadcrumbs
Ez-on-rails uses [loaf](https://github.com/piotrmurach/loaf) to show breadcrumbs.
The partial _shared/breadcrumbs.html.erb_ is included by the layout, hence if you define breadcrumbs, they will be rendered.

You are able to define breadcrumbs in the controller and the action.

```
class ArticlesController < EzOnRails::ResourceController
  breadcrumb 'Articles', :articles_path, only: [:show]
  ...

  def show
    breadcrumb @category.title, article_path(@article)
  end
end
```

The breadcrumbs make use of the inheritance of the controllers to determine the path that is shown.

Since every controller inherits from the __ApplicationController__ at the end, see the following example:
```
class ApplicationController < ActionController::Base
  breadcrumb 'Home', :root_path
end
```

if the articles show action is called now, the breadcrumb will be shown as Home -> Articles -> show.

Tip: Use before_action to create the breadcrumb entries.
Note that the EzOnRails::ResourceController already make use of this pattern. If you generated a resource using the [ezscaff](https://github.com/D4uS1/ez-on-rails/wiki/ezscaff) generator, you can change the content of the generated methods to change the breadcrumbs.

```
class ArticlesController < EzOnRails::ResourceController
  before_action :breadcrumb_articles
  ...

  def show
    breadcrumb @category.title, article_path(@article)
  end
  
  protected 
  
  def breadcrumb_articles
    breadcrumb 'Articles', :articles_path, only: [:show]
  end
end
```


