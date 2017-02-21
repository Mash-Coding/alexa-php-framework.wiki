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
|   `-- <skillName>/
|       `-- <languageCode>.json          -- a skills localization/translation config (optional)
|-- src/
|   `-- skills/
|       `-- <skillName>/                 -- a skills PHP source directory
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

### Amazon Developer Portal ###
As first thing to do you will have to login in the [Amazon Developer Portal](https://developer.amazon.com/edw/home.html), then navigate to the [Alexa Skill list](https://developer.amazon.com/edw/home.html#/skills/list) and click on `Add a New Skill`.
You will be asked for a whole bunch of information, such as the skills **type**, **name**, **invocation name** and so on. Let's get through them quickly...

#### Skill information ####
* __Skill Type__: specifies the interaction model you want use (in our case you have to choose `Custom`)
* __Language__: obviously the language of your skill (you may add additional ones later)
* __Application Id__: you can't change it, but it is __important__ for the framework (in the following we will refer to this Id with `<skillId>`)
* __Name__: the name of the skill that is displayed to customers
* __Invocation Name__: voice activiation command for the skill, `Alexa, ask <invocation name> ...`
* Global Fields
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
    <intentName> do {<possibleArgument>}
    ```

### alexa.json ###

### IntentClass ###
