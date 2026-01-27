# Known Problems and Fixes
## Search for association fields does not work
Association search fields are currently not whitelisted. This causes your search for associations just to refresh the page without any result.
This is a known issue that will be fixed in some future version, but currently you can use the following hotfix.

In your controller, overwrite the public __search_param__ method like the following:
```
class YourResourceController < EzOnRails::ResourceController
  ...

  # Overwrites the ez-on-rails method to provide additional search for associations.
  def search_params
    params[:q]&.permit(default_search_params(send(permit_render_info)) + [:relationname_attributename_cont])
  end

  ...
end
```

relationname must be the name of your __has_many__, __has_one__ or other relation. attributename must the be name of the attribute in the relation you want to search for.
