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

## OpenAPI Documentation

## API Version

## Search and Filters

## Authentication
Ez-on-rails provides two ways to sign into the api, token based and oauth.

The authenication is done by [devise token auth](https://github.com/lynndylanhurley/devise_token_auth).




