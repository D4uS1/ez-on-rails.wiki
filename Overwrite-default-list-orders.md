# Overwrite default list orders
The __EzOnRails::ResourceController__ and __EzOnRails::Api::ResourceController__ use a protected method __default_order__ to get the default attribute and direction the list results should be ordered by.
The default is _{ id: :asc }_. You can override this method to change the default order of any default list action (search and index).

```
class ArticlesController < EzOnRails::ResourceController 
  ...
  
  protected

  def default_order
    { name: :desc }
  end
end

class Api::ArticlesController < EzOnRails::Api::ResourceController 
  ...
  
  protected

  def default_order
    { name: :desc }
  end
end

``` 

As you can see, the result is expected to be a hash with the attribute as key and the direction as value.
Note that if you pass multiple orders, they are used for the index action, but only the first one is used by the search action.