# Overwrite default whitelisted parameters
The __EzOnRails::ResourceController__ and __EzOnRails::Api::ResourceController__ will use all keys of your [render info](https://github.com/D4uS1/ez-on-rails/wiki/Render-Info) to permit the parameters you can pass for update and create actions.

This method can be overriden.

If you want to customize the permitted parameters in an __EzOnRails::ResourceController__ you can override the protected method __permit_render_info__. This method must return a name to some render info that keys should be used to overwrite the permitted parameters.

```
...
protected

def permit_render_info
    return 'render_info_short'
end
...
```

If you want to customize the permitted parameters in an __EzOnRails::Api::ResourceController__ you can override the protected method __resource_params__. This method must just whitelist the parameters like you know from rails.

```
...
protected

def resource_params
    params.require(:article).permit(:name, :content)
end
...
```


