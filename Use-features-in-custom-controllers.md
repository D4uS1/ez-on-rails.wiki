# Use features in custom controllers
If you use any generator of ez-on-rails, the controllers inherit from the ez-on-rails controllers out of the box.
But if you implement your own custom controllers but also want to use features like e.g. the [permission system](https://github.com/D4uS1/ez-on-rails/wiki/Permission-System), you just need to inherit from __EzOnRails::ApplicatioController__.

```
class SomeController < EzOnRails::ApplicationController
  ...
end
```

The __EzOnRails::ApplicationController__ inherits from your base applications __ApplicationController__. Hence you can use the features of your base application, too.
