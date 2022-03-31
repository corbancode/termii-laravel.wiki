## Configuration

### For versions >= 6

You can publish TermiiLaravel's config file into your project by running:

``` bash
php artisan vendor:publish --provider="Corbancode\TermiiLaravel\Providers\TermiiServiceProvider"
```

Please set the following environment variables:

```
TERMII_API_KEY=
TERMII_SECRET_KEY=
TERMII_SMS_FROM=
TERMII_SMS_CHANNEL=
```