# Polymorphic associations
Since ez-on-rails needs the active record classes for automation purposes in some cases, polymorphic associations can cause problems here, because the classes can not be found automatically.

But it is not impossible. Ez-on-rails also provides the necessary functionality to use polymorphic associations with some custom tweaks in the _render_info_.

First of all, you need to define the __data__ attribute in the association to pass all available selectable associations for forms.

Suppose you have the models Payment, Organization and Customer. Payment has a target association that is polymorphic and can be an organization or customer.

```
def render_info_payment
  {
    target: {
      label: Payment.human_attribute_name(:target),
      data: Organization.all.to_a + Customer.all.to_a
    },
    ...
  }
end
```

This makes customers and organizations selectable on creating or editing a payment. But for now it uses its id values as labels.
The problem here: Defining a label_method the normal way is not possible if the attributes of the models differ.
In this case the customer may does not have a name, but has a first_name and last_name.
Hence we need a little trick here. We must define the label method on our own. The method must have the same name in both models.

```
class Customer < EzOnRails::ApplicationRecord
  ...
  def polymorphic_association_label
    "#{self.model_name.human}: #{first_name} #{last_name}"
  end
end

class Organization < EzOnRails::ApplicationRecord
  ...
  def polymorphic_association_label
    "#{self.model_name.human}: #{name}"
  end
end
```

Now we can use this method as label_method in the render_info.

```
def render_info_payment
  {
    target: {
      label: Payment.human_attribute_name(:target),
      label_method: :polymorphic_association_label,
      data: Organization.all.to_a + Customer.all.to_a
    },
    ...
  }
end
```

Thats is. You can now use polymorphic associations like default associations.

