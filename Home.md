# Vossistant development

Vossistant can run in two different ways. As a web service (i.e. you can host vossistant in yourwebsite.com) or as a standalone application (i.e. run it locally in your computer, just for yourself).

So, what are the Vossistant's diferrences between Web Service and Standalone? 

The Standalone version can execute commands in your computer. This could allow Vossistant to turn off your computer when you say "Turn off the computer", ask skype to make calls, and so on. This is not possible in the web service version.

> At the moment, both versions needs to be run within a browser (tested on Chrome), as it's the only way to make voice recognition work (Google stopped voice recognition in embedded chromes). In future versions, this will be solved by using third party APIs.

---- 

Read the following to know how to setup the development environment or check for more docs:

* [Internal application flow](https://github.com/joseconstela/vossistant/wiki/Internal-application-flow)
* [How to contribute](https://github.com/joseconstela/vossistant/wiki/How-can-I-contribute%3F)

----

## Starting your development environment

First of all, [install MeteorJS](https://www.meteor.com/install)

If you are using OSX or Linux: 
```
curl https://install.meteor.com/ | sh
```

### To start as a web service
```
meteor
```

This will create a web server running in the port ```3000``` by default. If you want to customise such port, use ```meteor --port <YOURPORT>```

### To start as standalone application

```
meteor --settings electrify-settings.json
```

> Vossistant is _standaloned_ with [electrify](https://atmospherejs.com/arboleya/electrify).