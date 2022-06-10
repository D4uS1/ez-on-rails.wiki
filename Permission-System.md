# Permission System
Ez-on-rails provides a permission system to restrict the access to pages and resources.
This permission system is group based and configurable in the user management of the [administration area](https://github.com/D4uS1/ez-on-rails/wiki/Administration-Area).
We recommend to save the basic restrictions to the seeds file. Some ez-on-rails generators like [ezscaff](https://github.com/D4uS1/ez-on-rails/wiki/ezscaff) or [ezapi](https://github.com/D4uS1/ez-on-rails/wiki/ezapi) generate default entries to restrict the access. This generators also provide specs to test the restrictions.

There are two types of restrictions we have to distinguish. The restriction to pages the user can call and the restriction to resources the user can own. Ez-on-rails does not only provide you with the ability to restrict the acces to actions, controllers and namespaces, it also provides the ability to define resources as "user owned resources". Those ownerships are restricted to the user who created the resource, but can also be shared to other users or groups.

In the following section you can read some details about the groups. This is recommended because there are some special groups you should know about. 

In the [page restrictions section](## Page restrictions) you can read how you can restrict the access to actions, controllers or namespaces.

In the [ownerships section](## Ownerships) you can read about the possibility to define the user owned resource and how to share them.

## Groups and group assignments
You can create as many groups as you want. Every group can be connected to a permission that restricts the access to some page or resource.
Every user can have multiple groups assigned.

Groups are defined as __EzOnRails::Group__ active record objects. The only thing you need to create a group is the __name__ attribute.

Groups are assigned to users over a has_many through association. The mapping records for this n to m relation are saved using __EzOnRails::UserGroupAssignment__ records. You can access the groups of a user by accessing his __groups__ attribute. This is just a has_many relation targeting the groups. On the other side you can access the users one group has assigned by using its __users__ attribute. This is a has_many relation, too.

There are two types of special groups you need to know about:

### The member group
Every user who is registered in your application is automaticly assigned to the __member__ group. This makes it easy to restrict the access to people who are signed in. If you just want to restrict the public access to some resource, you can make use of the member group.

You can not modify the member group and you can not unassign the member group from users.

### User groups
Every user who is registered in your application has a user group assigned.
This group is named exactly like the user's email. The name is automaticly updated is the user email changes.

The user group is the personal group of the user. Hence, the ez-on-rails permission system does not need to distinguish between users or groups of users. This makes it easy to restrict the access to single users rather than a group of users.

You can not modify the user group and you can not unassign the user group.

The group is meant to be a user group, if the user is assigned using the __user_id__ attribute of the group record.

## Page restrictions
To restrict the access to pages, you need to create __EzOnRails::GroupAccess__ records. This model holds the attributes __action__, __controller__ and __namespace__ and is assigned to a group using a belongs_to __group__ association.

As you can see, you can restrict the access to a single action, to all actions of a controller or to all controllers in a namespace.
If you define a record having one of this restriction, the access to a user requesting the page will be checked.

Note, if your action does not belong to any restriction, the action is public. If the action is public, everyone can access, even if he is not signed in.

The following diagram describes how the access to the page will be checked:
![](https://github.com/D4uS1/ez-on-rails/blob/main/EzOnRails/wiki-resources/images/permission-system.png?raw=true)

If the user requests a page, the system checks whether some restriction to the action exists. If there exists an action restriction, the access to the action will be checked. This is done by looking up the users groups. If the user is in the same group like the _EzOnRails::GroupAccess_ record that describes the restriction, the access will be granted. If he has no access, meaning he does not have the group assigned, the access will be denied.

If there does not exist some action restriction, the system will search for some controller restriction. If it exists, the system will lookup the groups of the user like it does for the actions. If the user has access, it is granted, if he does not have access, it is denied.

If there does not exist some action or controller restriction, the system will lookup for the namespace the controller is located in (if exists). If there exists a restriction to the namespace, the user access will be checked. If the user has access, the access is granted. Otherwise it is recjected.
Note that the system will handle every nested namespace, too. E.g. If the controller is in the namespace _namespace_one/namespace_two_, the access will be checked for _namespace_one/namespace_two_ and _namespace_one_. Every sub-namespace will be checked bottom up.

If there is no of this restrictions defined, the page will be considered as being public and the user gets access.

Here is an example how you can restrict the access to a controller. To restrict the access to actions or namespace, you just have to pass the corresponding values:
```
# create the group that can be assigned to any action, controller, namespace and user
group = EzOnRails::Group.create name: 'Articles Restriction Group'

# create the restriction to the controller
EzOnRails::GroupAccess.create group: group, namespace: 'content', controller: 'articles', action: nil

# assign the group to the user, hence the user can access it
user = User.find(1337)
user.groups << group
```

## Ownerships
It is pssible to define models as "user owned resources". If this is the case, only the user who created a record of this model can view, edit or destroy the record. Ez-on-rails manages the owner assignment automaticly. The only thing you need to do is to define that a model is an "Ownership Model". The model needs to have the "owner" field, that needs to be a belongs_to association to the user. If you created the model using the [ezscaff generator](https://github.com/D4uS1/ez-on-rails/wiki/ezscaff), the model will automaticly have the owner field appended.

If the resource has the owner field, the only thing you need to do is to create an __EzOnRails::OwnershipInfo__ record that defines the model as ownership. We recommend to do this in your application seeds, that usually are located in the __db/seeds.rb__ file.

```
EzOnRails::OwnershipInfo.find_or_create_by! resource: Article.to_s do |ownership_info|
  ownership_info.resource =  Article.to_s
  ownership_info.on_owner_destroy = :resource_destroy
end
```

As you can see, you can define what happens to the record if the owner is destroyed by defining the __on_owner_destroy__ attribute.
If the following options are possible:
* resource_nullify - Nullifies the owner field of the resource.
* resource_destroy - Destroys the resource by using __destroy__, hence all rails callbacks are executed
* desource_delete - Destroys the resource by using __delete__, hence rails callbacks are not executed

Now every record that is created will automaticly have the owner assigned to the current signed in user.
But it is also possible to share the resource to other groups or users.
The following section will describe how you can enable sharing and how this works.

## Sharing of Ownership resources
This part of the readme is currently in german. I will try to translate it soon:

Resourcen die als "Eigentum" gekennzeichnet sind, also diejenigen zu denen eine __OwnershipInfo__ existiert,
können freigegeben werden, sodass nicht nur der owner, sondern auch beliebige andere Benutzer Zugriff auf die Resource erlangen.

Um dies zu ermöglichen muss der Scaffold Generator (siehe [EzScaff](###ezscaff )) mit der Option __--sharable__ aufgerufen werden.

```
rails generate ez_on_rails:ezscaff SharableResource some_value:string --sharable
```

Nun enthält die Resource alle erforderlichen Beziehungen um die Freigabe zu erteilen.
Falls die Resource bereits existiert, aber bei der Erstellung kein __sharable__ Flag übergeben wurde, kann dies auch manuell ermöglicht werden, 
indem man zwei Dateien anpasst.
1. Im Model müssen folgende Beziehungen ergänzt werden:
```
...
  has_many :read_accesses, class_name: 'EzOnRails::ResourceReadAccess', dependent: :destroy, as: :resource
  has_many :read_accessible_groups,
           through: :read_accesses,
           source: :group,
           class_name: 'EzOnRails::Group'
  has_many :write_accesses, class_name: 'EzOnRails::ResourceWriteAccess', dependent: :destroy, as: :resource
  has_many :write_accessible_groups,
           through: :write_accesses,
           source: :group,
           class_name: 'EzOnRails::Group'
  has_many :destroy_accesses, class_name: 'EzOnRails::ResourceDestroyAccess', dependent: :destroy,  as: :resource
  has_many :destroy_accessible_groups,
           through: :destroy_accesses,
           source: :group,
           class_name: 'EzOnRails::Group'
...
```
2. Im Helper müssen in der __render_info__ folgende Teile hzinzugefügt werden:
```
...
      read_accessible_groups: {
        label: t(:'ez_on_rails.ownership_info.read_accessible'),
        label_method: :name
      },
      write_accessible_groups: {
        label: t(:'ez_on_rails.ownership_info.write_accessible'),
        label_method: :name
      },
      destroy_accessible_groups: {
        label: t(:'ez_on_rails.ownership_info.destroy_accessible'),
        label_method: :name
      }
...
```

Hierüber wird auch ersichtlich wie das System funktioniert.
Die Freigabe erfolgt über die Gruppen. Jedes Model kann drei Beziehungen zu Gruppen speichern:

1. read_accessible_groups
2. write_accessible_groups
3. destroy_accessible_groups

Wenn ein Benuter in der gleichen Gruppe ist, wie eine Gruppe die in _read_accessible_groups_ liegt, dann hat der Benutzer lesenden Zugriff auf die resource.
Wenn ein Benuter in der gleichen Gruppe ist, wie eine Gruppe die in _write_accessible_groups_ liegt, dann hat der Benutzer schreibenden Zugriff auf die resource.
Wenn ein Benuter in der gleichen Gruppe ist, wie eine Gruppe die in _destroy_accessible_groups_ liegt, dann hat der Benutzer die Erlaubnis, die Resource zu entfernen.

Die Vorraussetzung hierfür ist, dass in __OwnershipInfos__ ein Datensatz für die Resource existiert, und die Resource hier als __sharable__ markiert ist.
Der Owner hat natürlich immer vollen Zugriff auf die Resource.

Da zu jedem Benutzer eine Gruppe existiert, kann man über dieses System auch nicht nur Gruppen, sondern auch einzelnen Benutzern die Freigabe erteilen.

