# Change scaffold redirects
The __EzOnRails::ResourceController__ has the protected methods __after_create_path__, __after_update_path__ 
and __after_destroy_path__.

Those methods can be overriden to change the targets after the actions are executed succesfull.

```
class ArticlesController < EzOnRails::ResourceController 
...

  protected

  def after_create_path
     some_special_after_create_path
  end

  def after_update_path
     some_special_after_update_path
  end

  def after_destroy_path
     some_special_after_destroy_path
  end
end
```
