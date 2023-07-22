# Reject invalid request types

Ez-on-rails allows json and html request for __EzOnRails::ResourceController__ and __EzOnRails::ApplicationController__ actions and allows only json requests for __EzOnRails::Api::ResourceController__ and __EzOnRails::Api::BaseController__.

But sometimes you want to have an action only available for one format, eg. if you want to have some additional ajax functionality in a resource controller. In that case you can make use of the methods __json_request?__ and __html_request?__ that are defined in the __EzOnRails::ApplicationController__ controller. You can use them in a before action the following way:

```
class ArticlesController < EzOnRails::ResourceController
  ...
  before_action :invalid_request_type, unless: -> { json_request? }, only: [:tags]
  
  # GET /articles/:id/tags
  def tags
    ...
  end
  ...
end
```

This example disables html requests for the tags action in the articles controller. You can also use __html_request?__ to disable json requests. 

The __invalid_request_type__ you are calling here is defined in the __EzOnRails::ApplicationController__ raises an exception that returns a http status code 406 (not acceptable). Hence you do not have to implement any additional logic here. You just need to write the content of your needs in your action.