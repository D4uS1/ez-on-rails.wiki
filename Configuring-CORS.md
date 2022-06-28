# Configuring CORS
If you want to access the api actions using external clients you need to configure CORS entries.
Ez-on-rails uses [rack-cors](https://github.com/cyu/rack-cors) for this purpose.

The [ezapp generator](https://github.com/D4uS1/ez-on-rails/wiki/ezapp) created a file __config/initializer/cors.rb__ with outcommented suggestions about cors entries. You can just use them by replacing the entries with your domains.

