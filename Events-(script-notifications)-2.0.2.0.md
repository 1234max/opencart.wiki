In 2.1+ we have added a new events system, these are method notifications/hooks that are called when an action takes place.

**NOTE**

Since 2.1.0 the events system has been updated so that all models, views and controllers can be overridden. Before the update only model data could be overridden. 
  
**Why use Events? We have vQmod/OCmod that can do this for us...**

Code level changes can easily conflict, if 2 or more modules want to change some code you will run into conflicts very easily. Using Events you reduce this risk as each portion of code is isolated that does not modify any core code.

#### Registering your Events
When your module is installed you will want to register all events that your script needs.

*Load the model:*
```
$this->load->model('extension/event');
```

*Register your Event:*

```
$this->model_extension_event->addEvent(code, trigger, action);
```

Example

```
$this->model_extension_event->addEvent('my_theme', 'catalog/controller/catalog/product/before', 'folder/file/method');
```
##### Using Events

###### code
Code should be a unique code that is unique only to your extensions. you could use your OpenCart username then the name of the extension. the code is used to you can delete the event you have added should the user decide to uninstall your extension.

###### trigger

Trigger is the call being made to the controller, view, model, language, config file

###### Controller

###### Model

###### View



##### action

'folder/file/method'



$code

#### Removing your Event
When your module is uninstalled you will need to ensure that you remove all of the Events that you registered.

*Remove your Event:*
```
$this->model_extension_event->deleteEvent('my_module');
```

#### Using Events
Once your Event is registered you need to ensure that the controller method exists. In the example we have added an event that is triggered when a product is added. The file called would be *admin/controller/module/demo.php* and the method inside the demo controller class would be `eventSendAdminAlert()` and if you wanted to add an event to the front end (catalog) use *catalog/controller/module/demo.php*