# Overwrite or add default whitelisted parameters
Sometimes you need to add whitelisted paramters, hence they can be processed by your controllers default actions.
This is especially the case if you make use of json fields in your database. In many cases you save object or array data in those fields, hence you need to whitelist the content to make it possible to save this data using the rersource controllers.

You have two possibilities to provide those parameters.

## Method 1: Provide additional whitelisted parameters
EzOnRails provides the overridable protected method additional_permit_params in both, EzOnRails::Api::ResourceController and EzOnRails::ResourceController.

You can overwrite this method to provide additional whitelisted parameters.
It expects an array that is additionally past to rails __params.expect__ method.

```
...
prptected 
def additional_permit_params
  [
    some_example_json_object: [:some_property, :some_other_property],
    some_example_json_array: [[:some_property, :some_other_property]]
  ]
end
...
```

This makes the default CRUD actions of the controller accepting values like 

```
{
  some_example_json_object: { some_property: '1', :some_other_property: 2 },
  some_example_json_array: [{ some_property: '1', :some_other_property: 2 }]
}
```


## Method 2: Overwrite all whitelisted parameters
If you need (eg. for advanced security purposes) to overwrite all permitted parameters, you can overwrite the full process of parametr permitation.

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


