# Introduction #
Welcome to the alexa-php-framework wiki! Both the wiki and the framework are under heavy development and thus not considered stable as of now, but we are trying our best to keep it as stable as possible of course 👍 

## About ##
This framework is meant for fetching and processing requests send by an **Amazon Echo** device with object-oriented PHP.

### Amazon Echo? ###
For those who haven't heard about it yet: Amazon Echo is a cloud-based voice-interaction device. You just do things by saying them. Read more about it here: [amazon.com](https://developer.amazon.com/echo).


# Getting started #
## Requirements ##
For using this framework you will need at least the following:
* PHP >= 5.6
* cURL (if you want to make use of remote functionality of the DOMHelper and FileHelper)

## Installation ##
You can install the framework by using composer and thus adding it into your projects `composer.json` as follows:
```JSON
{
    "name": "your project",
    "description": "your projects description",
    "type": "project",
    "require": {
        "mash-coding/alexa-php-framework": "dev-master"
    },
    "repositories": [
        {
            "type": "vcs",
            "url": "https://github.com/Mash-Coding/alexa-php-framework"
        }
    ]
}
```

After having created/updated your `composer.json`, run `composer install` (or `composer update`) and composer should do all the work for you!

_Note: Currently this repository isn't listed in Packagist, which is why you have to specify the git-repository manually (and as `dev-master`)._

## Setup ##
### Project structure ###
For easiest setup (without changing the configs too much), we recommend you to use the following project structure:
```
.
|-- composer.json                        -- your projects composer config
|-- config/
|   `-- alexa.json                       -- your projects config
|-- lang/
|   `-- <languageCode>.json              -- your projects localization/translation config (optional)
|   `-- <skillAlias>/                    -- <skillAlias> is in lowercase with underscores instead of spaces
|       `-- <languageCode>.json          -- a skills localization/translation config (optional)
|-- src/
|   `-- skills/
|       `-- <skillAlias>/                 -- a skills PHP source directory
|           `-- intents/
|               `-- <intentClass>.php    -- a skills intent PHP class
|-- vendor/                              -- composer-generated vendor directory
|   |-- mash-coding/
|   |   `-- alexa-php-framework/         -- this frameworks directory
|-- views/                               -- directory for views
`-- web/                                 -- your projects public directory
    `-- index.php
```

### index.php ###
You can implement/execute the framework with the following lines:
```PHP
<?php
    require __DIR__ . '/../vendor/autoload.php';
    define('DEBUG', false);
    \MashCoding\AlexaPHPFramework\Request::run('/config/alexa.json');
```
Yes, it really is just that simple! The most work is done in the _config-file_ and in the _intent-classes_, though even there you haven't necessarily that much work!

## Your first skill ##
To get your first self-made skill running, there are only a few things to do:
* setup your skill on [developer.amazon.com](#amazon-developer-portal)
* edit the [alexa.json](#alexa.json)
* create the [IntentClass](#intentclass)
* and then [test your skill](#test-your-skill)

### Amazon Developer Portal ###
As first thing to do you will have to login in the [Amazon Developer Portal](https://developer.amazon.com/edw/home.html), then navigate to the [Alexa Skill list](https://developer.amazon.com/edw/home.html#/skills/list) and click on `Add a New Skill`.
You will be asked for a whole bunch of information, such as the skills **type**, **name**, **invocation name** and so on. Let's get through them quickly...

#### Skill information ####
* __Skill Type__: specifies the interaction model you want use (in our case you have to choose `Custom`)
* __Language__: obviously the language of your skill (you may add additional ones later)
* __Application Id__: you can't change it, but it is __important__ for the framework (in the following we will refer to this Id with `<skillId>`)
* __Name__: the name of the skill that is displayed to customers
* __Invocation Name__: voice activiation command for the skill, `Alexa, ask <invocation name>...`
* Global Fields (apply to all languages)
  * __Audio Player__: set to true if your skill will play audio as response (currently not supported by the framework)

#### Interaction model ####
* __Intent Schema__: kind of the config for the skill on the amazon server, f.e.:

    ```JSON
    {
      "intents": [
        {
          "intent": "<intentName>",
          "slots": [
            {
                "name": "<possibleArgument>",
                "type": "<type>"
            }
          ]
        },
        {
          "intent": "AMAZON.HelpIntent"
        }
      ]
    }
    ```

* __Custom Slot Types__: if you use custom slot types, insert them here (see [this](https://developer.amazon.com/appsandservices/solutions/alexa/alexa-skills-kit/docs/defining-the-voice-interface#custom-slot-types) for more details)
* __Sample Utterances__: basically possible sentences/commands to use for users, f.e.:

    ```
    <intentName> say {<possibleArgument>}
    ```
    which makes it possible to say `Alexa, ask <skillName> to say hello world`. Be advised that you should use **clear differences** for saying different intents (adding another intent like `<anotherIntent> make {<anotherArgument>}` will surely cause trouble to Alexa).

#### Configuration ####
* __Service Endpoint Type__: since we want to use the this PHP framework on our own server, choose `HTTPS`
  * _Geographical region_: you may choose different servers for the regions (might be important for performance)
  * _Region input_: insert the url to your projects public folder
* __Account Linking__: choose this if the user will be required to be authenticated in order to use functions of your skill (not supported by this framework yet)

#### SSL Certificate ####
* __Certificate for Endpoint__: choose what fits for your server (be advised though that **publishing a skill** is not possible when providing a self-signed certificate)

#### Publishing Information ####
* Global Fields (apply to all languages)
  * __Category__: choose category which fits/describes your skill best
  * __Sub Category__: kind of self-explanatory, right?
  * __Testing Instructions__: these are special comments and/or instructions for the testing personal of Amazon, which will not be published to users
  * __Countries & Region__: select for which countries/regions you want your skill be available for
* __Short Skill Description__: this text will be displayed in the skill list of the Alexa App
* __Full Skill Description__: A much more detailed text about all features and requirements or even some instructions of how to set this skill up (f.e. if you want the user to register on your page in order to use the skill)
* __Example Phrases__: give users a quick start about what to say in order to get your skill functioning
* __Keywords (Optional)__: specify some keywords, so users find your skill much easier
* Images (will be inserted into the grey speech bubble)
  * __Small Icon__: 108 x 108 pixel image for smaller displays
  * __Large Icon__: 512 x 512 pixel image for larger displays

#### Privacy & Compliance ####
* Global Fields
  * __Privacy__
    * _in-skill purchases_: can the user do purchases from within the skill (f.e. `Alexa, ask <skill> to buy a game`)
    * _information collection_: will you use the requests send to your server to f.e. save search habits or personal information?
    * _children under 13_: does your skill target children under the age of 13?
  * __Compliance__
    * _Export compliance_: may your skill be used wherever Amazon likes / as you selected in [Publishing Information](#publishing-information)?
* __Privacy Policy URL (Optional)__: if you have a privacy policy, you may link it here
* __Terms of Use URL (Optional)__: if you have terms of use, you may link them here

### alexa.json ###
Now that we are done configuring our skill in the backend of Amazon, we can now proceed to setting the skill up on our server. The config, in our case located under `/config/alexa.json`, will be loaded and will override the default config of the framework, located under `/vendor/mash-coding/alexa-php-framework/config/default.json`. Since the config-files will be merged recursively, it is possible to change every single property of the default config (f.e. you can override the used namespace for skills or set another path to load the skills from or whatever else).
For setting up your, at Amazon defined, skill, you will have to write the `alexa.json` like this:
```JSON
{
  "skills": {
    "<skillId>": {
      "name": "<skillName>",
      "invocationName": "<skillInvocationName>",

      "help": {
        "text": "<basic description of your skill, read by Alexa when intent 'AMAZON.HelpIntent' is defined and user says 'Alexa, ask <skillInvocationName> help",
        "examples": [
          "<you may provide example sentences here>",
          "<additionally you can use '{{}}' to get basic skill details>",
          "Alexa, ask {{invocationName}} to say hello world"
        ]
      },

      "intents": {
        "<intentName>": {
          "intentClass": "<phpClassOfTheIntent>",
          "actions": {
            "<actionName>": ["<arguments>"],
            "<you may define multiple actions>": ["<possibleArgument>"],
            "<they may not use the exact same arguments though>": ["<possibleArgument, framework will call first action>"],
            "<you may specify no argument>": []
          }
        },

        "<anotherIntent>": {
          "intentClass": "<...>",
          "actions": "{
            <...> 
          }"
        }
      }
    }
  }
}
```
_Note: Be advised that the framework will automatically append `Intent` to the `<phpClassOfTheIntent>`!_

### IntentClass ###
After having set up our basic config, we can now go on with writing our PHP-class, which should be located, by default, in `/src/skills/<skillAlias>/<phpClassOfTheIntent>Intent.php`:
```PHP
<?php
    namespace <config.namespace.skills, default.json: 'app\skills\'>\<skillAlias>\intents;

    class <phpClassOfTheIntent>Intent extends Intent
    {
        public function action<actionName> ($slots) {
            // you can access the currently executed skills details
            $Skill = $this->Skill;

            // $this->Response is the object which will return the answer to Alexa
            $this->Response
                ->respond("action '<actionName>' from skill '" . $Skill->name . "' called with: " . $slots['<possibleArgument>']);
        }
    }
```

### Test your skill ###
That's it! It wasn't that difficult was it?
Now that you have set up the framework, you may define multiple skills which direct their requests to your project, you just have to change the `alexa.json` accordingly!
By default, when you create a skill in the [Amazon Developer Portal](#amazon-developer-portal), the skills debug-mode will enabled, which means that you can use it with your Amazon Echo device before it was published (to test it obviously).
If you have followed the instruction steps, you now should be able to say `Alexa, ask <skillInvocationName> to say hello world` and theoretically Alexa should answer `action '<actionName>' from skill '<skillName>' called with: hello world`.
