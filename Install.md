You can install the package via composer require command:

```shell
composer require devio/eavquent
```

Or simply add it to your `composer.json` dependences and run composer update:

```json
"require": {
    "devio/eavquent": "dev-master"
}
```

<a name="laravel-setup"></a>
### Laravel set up

If you are using Laravel just include the `EavquentServiceProvider` to the providers array in `config/app.php`. It will bootstrap the package for us:

```php
'providers' => [
    ...
    Devio\Eavquent\EavquentServiceProvider::class
    ...
]
```

Once the Service Provider is loaded, we just have to publish the package assets:

```shell
php artisan vendor:publish --provider="Devio\Eavquent\EavquentServiceProvider"
```

And then just run the database migrations:

```shell
php artisan migrate
```

<a name="framework-agnostic"></a>
### Framework agnostic set up

In case you are using Eloquent out of a Laravel/Lumen application, we need a little bit more of set up...

TODO...
