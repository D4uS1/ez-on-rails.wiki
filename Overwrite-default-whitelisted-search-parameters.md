# Overwrite default whitelisted search parameters
The __EzOnRails::ResourceController__ will use all keys of your [render info](https://github.com/D4uS1/ez-on-rails/wiki/Render-Info) to permit the parameters you can pass for search actions.

This method can be overriden.

If you want to customize the permitted parameters in an __EzOnRails::ResourceController__ you can override the public method __search_params__. This method must permit a q object holding the keys followed by the search methods.

```
...
def search_params
   params[:q]&.permit(:name_cont, :name_eq, :content_cont)
end
...
```

The default behavior of this method is to accept all keys that are returned by __permit_render_info__ followed by every [search matchers of ransack](https://activerecord-hackery.github.io/ransack/getting-started/search-matches/).

You can also change only the keys like described [here](https://github.com/D4uS1/ez-on-rails/wiki/Overwrite-default-whitelisted-parameters).


