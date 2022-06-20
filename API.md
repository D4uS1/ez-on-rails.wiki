# API
The API endpoints for your application that were generated using the [ezapi generator](https://github.com/D4uS1/ez-on-rails/wiki/ezapi) are available over the __api__ namespace. 

The generator uses [rswag](https://github.com/rswag/rswag) to generate tests and openAPI specs automaticly. The openAPI specifications can be requested by calling __your-base.domain/api-docs__.
Details of the openAPI documentation and how you can change them are explained in the [openAPI section](## OpenAPI Documentation).

In case you want to do breaking changes to your apis and your clients should not be able to expect the old behavior, there is an api version defined constant you can control. See the [api version section](## API Version) for details.

If you generated an endpoint to a resource that were generated using the [ezscaff generator](https://github.com/D4uS1/ez-on-rails/wiki/ezscaff), the endpoint will have the default rest actions and additionally will have a search action.
The search action is explained in the [search and filters section](## Search and Filters) in detail. All other actions can be called like you know it from rails.

The generator creates an access restriction for the [permission system](https://github.com/D4uS1/ez-on-rails/wiki/Permission-System) by default. Hence initial all actions are only accessible for signed in users. You can change the access restrictions or delete them to make the endpoints public by just editing the __db/seeds.rb__ file.

The [authentication](## Authentication) sections shows the ways to authenticate the users.

Note that all requests to the api are expected to be in JSON format. If you do not pass the header __'ACCEPT': 'application/json'__ your request will be not accepted using the not acceptable http response (406).

Ez-on-rails has some build in api actions out of the box. Those can eg. return user information or handle direct upload. See the [existing api actions](## Existing API actions) section for details.

## OpenAPI Documentation
The [ezapi generators](https://github.com/D4uS1/ez-on-rails/wiki/ezapi) generates entries for your requested endpoints in the openAPI documentation using [rswag](https://github.com/rswag/rswag).

To change the documentation, you need to change the integration spec file that was generated using the api generator.
Refer to the [rswag](https://github.com/rswag/rswag) documentation for detailed information about its DSL and how to change them.

If you generated a REST endpoint for some resource, the ezapi generator created two schema entries in the __spec/swagger_helper.rb__ file. Those schemas are used inside the integration spec to generate the parameters and results documentation.
* The generated __<ResourceName>Properties__ schema holds all properties except the id, created_at, updated_at and owner of the model. This is used to describe eg. update and create parameters.
* The __<ResourceName>__ schema inherits from the properties schema and adds the  excluded fields by adding all from the __EzOnRailsRecord__ schema

Beside the __EzOnRailsRecord__ schema, that holds id, created_at, updated_at and owner properties, there are two other schemas you should know about:
* The __RailsFileBlob__ schema is used for direct uploading files
* The __UserProfile__ schema is used for the existing api actions for the own user management, see [existing api actions](## Existing API actions) for details
* The __SearchFilter__ and __SearchFilterComposition__ schemas are used for search actions, see [search and filters](## Search and Filters) for details

The ezapi last step is updating the openAPI spec.
If you changed something or want to regenerate the openAPI, you have to call:

```
rails rswag:specs:swaggerize
```

Now the updated api documentation can be requested by the __/api-docs__ path.

## API Version
The [ezapp generator](https://github.com/D4uS1/ez-on-rails/wiki/ezapp) creates the initializer __config/initializers/api.rb__ that holds the constant __API_VERSION__. This constant holds some string of the api version your api is currently running on.

This version is used by every action to check the current version against the clients requested version.
If this versions do not match, the request will return the http status code gone (410).

Therefore every api request needs to have the __api-version__ header variable. 

This enables you to prevent clients from calling api actions that were recently changed.
Your client needs to take care about this and request an application update to be able to request the api again.

## Search and Filters
If you generated some api endpoints using the [ezapi generator](https://github.com/D4uS1/ez-on-rails/wiki/ezapi) that targets a resource you previously generated using the [ezscaff generator](https://github.com/D4uS1/ez-on-rails/wiki/ezscaff) (using the --resource <ResourceName> argument), a search action will be created beside the default REST actions.

This search action enables you to request a set of records matching a passed filter.

The schemas _SearchFilter_ and _SearchFilterComposition_ describing the filters for the openAPI spec are generated in the __spec/swagger_helper.rb__ file. Those schemas are used for the openAPI search endpoint documentation.

You can search for values directly, by passing the __filter__ parameter that holds something like the following example:
```
filter: { 
  field: 'name', 
  operator: 'contains', 
  value: 'development' 
}
```
This will return all records of your target REST endpoint that names contain the value 'development'.

The __field__ parameter holds the name of the field the __operator__ should be applied to with the specified __value__. The following operators are possible:
* eq - equals
* neq - equals not operator
* isnull - is null
* isnotnull - is not null
* lt - less than 
* lte - less than or equal
* gt - greater than
* gte - greater than or equal
* contains - contains
* doesnotcontain - does not contain
* isempty - is empty
* isnotempty - is not empty

You can also combine filters, for example:
```
filter: { 
  logic: 'and', 
  filters: [
    { 
      field: 'name', 
      operator: 'contains', 
      value: 'development' 
    }, 
    { 
      field: 'created_at', 
      operator: 'gt', 
      value: '2022-01-01' 
    }
  ]
```
This will return all records of your target REST endpoint that names contain the value 'development' that were created after 2022-01-01. 

The __logic__ parameter can connect the filters using _and_ or _or_.

The search is executed using the [scoped_search](https://github.com/wvanbergen/scoped_search).
The allowed searchable fields are all fields of your model.
Those are defined by the following line of code you can find in your generated model class:
```
  scoped_search on: self::search_keys
```
If you want to change the searchable fields, you must overwrite the class method __search_keys__ or provide the fields on your own.
You can also make use of everything you need to change the behavior of your search. Just refer to the [scoped_search](https://github.com/wvanbergen/scoped_search) documentation to see whats possible.

Tipp: Beside the filter parameter, you can also pass __page__ and __page_size__ to the default search actions to paginate the results.
You can also add __order__ and __order_direction__ parameters to sort the results.
_page_ is zero based. The first page is zero. _page_size_ is one based. This is the same behavior like on arrays.
The _order_ direction can be _asc_ or _desc_ and the _order_ field any attribute of your model.


The following part of the documentation is written in german and partially not up to date. I will update the parts in the near future.

## Authentication
Ez-on-rails provides two ways to sign into the api, token based and oauth.

The authenication is done by [devise token auth](https://github.com/lynndylanhurley/devise_token_auth).


### Bearer
Es ist möglich Benutzer in EzOnRails mittels Bearer Tokens zu authentifizieren.
Dies ist insbesondere dann sinnvoll, wenn eine API existiert, die nur für bestimmte Nutzer zugänglich sein soll.
Im Gegensatz zu OAuth existiert hier aber kein Workflow für einen Login Prozess.
Hat man also Beispielsweise eine App und ein Login-Formular direkt in der App, ohne das man zum Login den Benutzer weiterleiten möchte,
ist Bearer die richtige Wahl.

### Authentifikation
Um einen Bearer Tokem zu erhalten muss ein POST Request auf den Pfad __api_user_session_path__ ausgeführt werden. Voll ausgeschrieben ist dieser Pfad __/api/auth/sign_in__.
Der Request muss im JSON Format geschehen und muss die folgenden Angaben enthalten:
* email
* password

Zurückgegeben wird nun ein Objekt für die folgende Authentifikation.
Die folgenden Angaben müssen vom Client gespeichert und für den nächsten Request übermittelt werden (im header).

* uid
* access-token
* client

ACHTUNG: Mit jedem Request wird der _access-token__ ausgetauscht. In der Antwort des Requests befindet sich dann der Token für den folgenden Request.

### OAuth
#### Einrichtung über vorinstallierte OAuth Schnittstellen
EzOnRails liefert einige OAuth Schnittstellen mit, für die lediglich die Angaben zur Applikation im Initializer 
angegeben werden müssen.
Dazu muss in der Datei __config/devise_omniauth.rb__ die jeweilige OAuth Schnittstelle angegeben werden.
Es ist empfehlenswert die Angaben für die Applikationen über die Raiols credentials abzuspeichern.

Beispiel Gitlab:
```
Rails.application.config.middleware.use OmniAuth::Builder do
  provider :gitlab,
           Rails.application.credentials.omniauth[:gitlab][:uid],
           Rails.application.credentials.omniauth[:gitlab][:secret],
           scope: 'read_user'
end
```

Die folgenden Anbieter sind vorinstalliert und erfordern abgesehen vom Eintrag keinen weiteren Schritt.
* Gitlab

#### Einrichtung eigener OAuth schnittstellen
Um einen weiteren Anbieter hinzuzufügen müssen folgende Schritte durchgeführt werden.

1. Gem installieren: Für die OAuth Implementation wird Devise Omniauth genutzt. 
Eine Liste der verfügbaren Gems findest du [hier](https://github.com/omniauth/omniauth/wiki/List-of-Strategies).

2. Die Applikation beim Anbieter erstellen. (Die Credentials sollten im Rails credentials store abgelegt werden)

3. Im Initializer ____config/devise_omniauth.rb__ den Eintrag für den Anbieter erstellen.
 
4. Einen Callback für doe Oauth Schnittstelle einrichten.
Dazu kannst du den Generator [ezuser](###ezuser) benutzen. Benötigt wird von den erstellten Dateien nur der Controller
__app/controllers/users/omniauth_callbacks_controller.rb__, alle anderen Dateien können entfernt werden.

Hier musst du den Callback einrichten. Orientier dich dabei am besten an den bereits vorhandenen Callbacks. Wenn du dir unsicher bist und denkst das deine
Schnittstelle die korrekten Scopes eingetragen hat und die Daten entsprechend liefert, kannst du auch einfach den __default_callback__ in der Klasse verwenden.

Bitte beachte, dass der Beutzer die Datenschutzerklärungen akzeptieren sollte. Aus diesem Grund gibt es im Falle der nicht Existens eines 
Benutzers im Default Callback eine Weiterleitung zu einem Formular, wo der Benutzer die Erklärung akzeptieren muss. Das solltest du 
auf jeden Fall in deinem Callback beibehalten.

5. Ggf. Den Link für die Anmeldung iom Login Formular einfügen, alölerdings sollöte das in den Standard Formularen bereits automatisch geschehen.

#### Authentifikation
Nachdem der Benutzer sich eingeloggt hat erhält er einen Token, den er bei den weiteren Requests im Header übergeben muss.
Im HTTP Header muss dieser Token dann immer übergeben werden mit jedem Request. Das Header Attribut heißt hierbei auch __authorization__.

#### Authentifizierung
Wenn die API Schnittstelle authentifizierbar sein soll, kann dies über die Option __--authenticable__ angegeben werden.
In diesem Fall werden im Header für die Requests Informationen zur Authentifikation erwartet.
Dieses wird in den integrationstests automatisch berücksichtigt.
__authenticable__ kann dabei den Wert __bearer__ oder __oauth__ haben, je nachdem für welche Methode der API Authentification man sich entscheidet.

```
rails generate ez_on_rails:ezapi Human --resource Human --authenticable bearer
```

### Eigener OAuth Provider
EzOnRails liefert  für den API Zugriff einen Oauth Provider mit (über doorkeeper).
Für die OAuth Zugriffe müssen die entsprechenden Applikationen angelegt werden.
Dies geschieht über den Aufruf der Applikationsseite unter __oauth/applications__.

Man muss als Administrator eingeloggt sein um die Applikationen einzutragen.
Als Callback Url muss der der Pfad __omniauth/email/callback__ angegeben werden.

Anschließend müssen die nach der Erstellung angezeigten Angaben in den credentials hinterlegt werden.

```EDITOR=vim rails credentials:edit```

dort eintragen:
```
...
omniauth:
  ez_on_rails: 
    uid: [DIE ANGEZEIGTE UID AUS DEN APPLIKATOIONEN]
    secret: [DAS ANGEZEIGTE SECRET AUS DEN APPLIKATIONEN]
...
```

Nun muss in der __config/initializes/devise_omniauth.rb__ folgender Eintrag erstellt werden (Im Default ist dieser bereits vorhanden und
muss nur auskommentiert werden.)
```
...
 provider :email,
           Rails.application.credentials.omniauth[:email][:uid],
           Rails.application.credentials.omniauth[:email][:secret],
          scope: 'profile email'
...
```

Die Authentifikation erfolgt nun über den Pfad __api/auth/email__.

Der Provider heißt wegen devise_token_auth email. Das hängt damit zusammen, dasss wir nicht wollen, das nach dem Einloggen ein neuer Benutzer mit der Info des 
Providers ez_on_rails angelegt wird.

Des weiteren findet wie üblich der Tokenaustausch statt.


## Existing API actions


