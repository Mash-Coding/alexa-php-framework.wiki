The _index.php_ is the [Alpha and Omega](https://en.wikipedia.org/wiki/Alpha_and_Omega) of your whole script, since it will include the autoloader, define an environment and then starts validating and fetching the request, before it prints the response for the sending device.

<br>
## Purpose ##
As stated above, the _index.php_ will read the request, validate it and then produce a valid response and all that without your doing. You are the one defining which request may be passed towards the handler (with the [alexa.json](/Mash-Coding/alexa-php-framework/Documentation:-alexa.json)) and what the response will be like (by using your own [Intent object](/Mash-Coding/alexa-php-framework/Documentation:-Intent)).

<br>
## Possibilities ##
### Basic index.php ###
```PHP
<?php
    require __DIR__ . '/../vendor/autoload.php';
    define('DEBUG', false);
    \MashCoding\AlexaPHPFramework\Request::run('/config/alexa.json', null);
```
#### autoloader ####
The autoloader is provided by composer and always will be in `/vendor/`. It knows exactly where each PHP class is located at and thus makes is possible for us to easily use all, by the composer.json required, resources.

#### DEBUG constant ####
This constant is optional, but in the beginning really helpful. If it's true, the script will, whenever an Exception gets thrown, append a [card](https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/providing-home-cards-for-the-amazon-alexa-app) to the response and set the content to be the Exceptions message and the whole request. With that you can understand better, why the script didn't work or did something wrong.
Additionally you can use it anywhere you like in your [intent actions](/Mash-Coding/alexa-php-framework/wiki/Documentation:-Intent#actions).

#### [Request::run()](/Mash-Coding/alexa-php-framework/wiki/Documentation:-Request#run) ####
This method of the [Request class](/Mash-Coding/alexa-php-framework/wiki/Documentation:-Request) provides you with some parameters to change the behaviour of your script, see [Request::run()](/Mash-Coding/alexa-php-framework/wiki/Documentation:-Request#run) for further details.