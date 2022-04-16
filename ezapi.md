# ezapi - generator
This generator creates an REST api endpoint for either a resource or actions of your choice.
Additionally the generator provides integration specs for your actions, especially to be able to build an OpenAPI specification using [rswag](https://github.com/rswag/rswag).

You can read details about the concepts for api endpoints using ez-on-rails [here](https://github.com/D4uS1/ez-on-rails/wiki/API).

The generated actions return values in json format using [jb](https://github.com/amatsuda/jb) views.

To generate a REST api endpoint for a resource you previously generated using [ezscaff](https://github.com/D4uS1/ez-on-rails/wiki/ezscaff), execute the following command:

```
rails generate ez_on_rails:ezapi Article --resource Article --authenticable bearer
```

This command creates default REST actions to create, update, destroy, show, list and search records of your resource.

Your endpoints are protected using bearer authentication. You either can use bearer, oauth or no authentication.
Note that if you do not pass any authentication method, your actions will be public.
The permission to restrict the access to your endpoints will be written to the seeds. Hence you have to call __rails db:seed__ after the generation to restrict the access.
To understand how the permission system works you can have a look at the permission systems [concept page](https://github.com/D4uS1/ez-on-rails/wiki/Permission-System)

The controllers, views, and specs are located in the api namespace, hence you have to look in the api subfolder to locate them.

The generated integration specs are also used to create an OpenAPI specification. To accomplish this the needed json schemas are written to the __swagger_helper__ located in the __spec__ folder. The api generator calls the command to create the OpenAPI specification. If you changed something and you need to refresh the OpenAPI spec, you have to call __rails rswag:specs:swaggerize__. Consider reading the docs related to [rswag](https://github.com/rswag/rswag) to get comfortable with the concept of creating the specification using the integration specs.
The resulting documentation is available at __https://your-domain.de/api-docs__.

Beside the integration specs, request specs are also generated. They are used to check the functionality and permissions. 

To generate an endpoint that is not related to a resource execute the following command:

```
rails generate ez_on_rails:ezapi SystemStatus show report --authenticable bearer
```

This will create the two api barebone actions show and report in the system_status controller in the api namespace.
This also creates some empty jb files and specs.

## Options
If you only want to create barebones for customizable api actions you just have to pass the Name of your Endpoint as first parameter, followed by the names of the actions. 
Alternatively you can generate the full REST endpoint for a resource by passing:
 
* --resource ResourceName

In both cases you can restrict the access to your application by passing:

* --authenticable bearer
  * Alternatively you can pass oauth here

## The following steps are executed by the generator
### 1.

