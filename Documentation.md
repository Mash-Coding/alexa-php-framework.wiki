In the following you can find an overview of different files and/or classes of the framework, which you will be able to use for developing your own Alexa-skill-handler.

_Be advised that this framework still is under development, so huge changes, which won't be updated here immediately, may happen._

<br>
## [index.php](/Mash-Coding/alexa-php-framework/wiki/Documentation:-index.php) ##
The index page is just a minor but mandatory part of the framework. Without it, there wouldn't be any execution of files and thus no request detection and response generation.

<br>
## [JSONObject](/Mash-Coding/alexa-php-framework/wiki/Documentation:-JSONObject) ##
Since _every request and every response will be formatted as JSON_, this class will probably play a major role in your project. This is why it has its own page 👍 

<br>
## [Request](/Mash-Coding/alexa-php-framework/wiki/Documentation:-Request) ##
The request to the server is the very beginning of the execution of your script and this class helps you organizing this request and detecting different properties (f.e. if the sending device is capable of playing audio responses) of it.

<br>
## [Request Handlers](/Mash-Coding/alexa-php-framework/wiki/Documentation:-Request-Handlers) ##
The request handlers will be called by the requests type. So a usual request from an Amazon Echo device will probably be an `IntentRequest`, since the user has _an intent behind his command_ to Amazon Echo.

<br>
## [Intent](/Mash-Coding/alexa-php-framework/wiki/Documentation:-Intent) ##
In most cases a request, sent by an Amazon Echo device, will contain an intent since the user wants your script to do something. This is why intents take an important position in your script and are used for setting the responses content based on the sent data/information.

<br>
## [Response](/Mash-Coding/alexa-php-framework/wiki/Documentation:-Response) ##
Whatever you do in your script, _the sending device **always** expects a valid response_ as answer to its request. Else the device will throw an error that it couldn't handle the response or that problems occurred while communicating with the server.

<br>
## [Exceptions](/Mash-Coding/alexa-php-framework/wiki/Documentation:-Exceptions) ##
Every developer knows of the term 'Exception' and in this framework they play a special role, as you will see when checking the [documentation page](/Mash-Coding/alexa-php-framework/wiki/Documentation:-Exception) out.

<br>
## [Helpers](/Mash-Coding/alexa-php-framework/wiki/Documentation:-Helpers) ##
Helpers do primarly as their name states... they surely will make your life/script easier by helping you wherever they can.