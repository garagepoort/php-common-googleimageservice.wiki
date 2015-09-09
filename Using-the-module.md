# Using the library

## Installation

### Add dependency in your composer.json.

    "require": {
       ...
       "bendani/php-common/google-image-service": "dev-master"
    },
    "repositories": [
       {
         "type": "vcs",
         "url": "https://github.com/garagepoort/php-common-googleimageservice.git"
       }
    ]

### Add the service provider in the app.php file under the providers array

    'providers' => array(
        ...
        'Bendani\PhpCommon\GoogleImageService\Providers\GoogleImageServiceProvider'
    ),

### run command to generate the config files
    |--laravel 4
    php artisan config:publish bendani/php-common/google-image-service

    |--laravel 5
    php artisan vendor:publish --provider="Bendani\PhpCommon\GoogleImageService\Providers\GoogleImageServiceProvider"

### Overwrite googleImageCx and googleImageKey in the generated config file

    	'googleImageCx' => '003701006117915782863%3Agrbhoeigwrg',
	'googleImageKey' => 'AIzaSyBPkSNgxg9ZjRgYnS0Fj6fZ9xw-Xn5l_pw',

## Include in your page

    @include('GIS::googleImageSearch', array('imageUrlInput' => $imageUrlInput,'contentDivId' => $contentDivId))