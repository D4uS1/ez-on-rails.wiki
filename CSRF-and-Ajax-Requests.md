# CSRF and Ajax Requests
Ez-on-rails modifies ajax requests to make them work out of the box with csrf tokens.
All ajax requests of axios will be appended by the CSRF token given by the field having the selector _meta[name=csrf-token]_.

The [ezapp generator](https://github.com/D4uS1/ez-on-rails/wiki/ezapp) creates the initializer __config/initializers/form_security_token.rb__.
This initializer configures rails to generate a CSRF token for every form produced by a form builder.

This should secure your ajax calls to be done only by your application.

Note that this is only important to know if you use javascript in your rails views. This does not affect the api endpoints.

