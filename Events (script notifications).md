**THIS INFORMATION IS CURRENTLY OUT OF DATE DUE TO RECENT CHANGES - IT WILL BE UPDATED SHORTLY**


In 2.0+ we have added Events, these are method notifications/hooks that are called when an action takes place.

> Why use Events? We have vQmod/OCmod that can do this for us...

Code level changes can easily conflict, if 2 or more modules want to change some code you will run into conflicts very easily. Using Events you reduce this risk as each portion of code is isolated that does not modify any core code.

#### Registering your Events
When your module is installed you will want to register all events that your script needs.

*Load the model:*
```
$this->load->model('tool/event');
```

*Register your Event:*
```
$this->model_tool_event->setHandler('admin_add_product', array(
    'type' => 'module', 
    'code' => 'demo', 
    'method' => 'sendAdminAlert')
);
```

You can also pass in an optional 3rd parameter for the store id. This will then only trigger the Event for a specific store. This is not true for admin Events, these will always be triggered (admin events always start with an admin_ name)

#### Removing your Event
When your module is uninstalled you will need to ensure that you remove all of the Events that you registered.

*Remove your Event:*
```
$this->model_tool_event->removeHandler('admin_add_product', array(
    'type' => 'module', 
    'code' => 'demo', 
    'method' => 'sendAdminAlert')
);
```

#### Using Events
Once your Event is registered you need to ensure that the controller method exists. In the example we have added an event that is triggered when a product is added. The file called would be *admin/event/module/demo.php* and the method inside the demo controller class would be `sendAdminAlert()` and if you wanted to add an event to the front end (catalog) use *catalog/event/module/demo.php*

#### Product Attributes & groups
| Event name                          | Params                   |
| ------------------------------------|:------------------------:|
| pre.admin.add.attribute             | -                        |
| post.admin.add.attribute            | (int)attribute_id        |
| pre.admin.edit.attribute            | -                        |
| post.admin.edit.attribute           | (int)attribute_id        |
| pre.admin.delete.attribute          | (int)attribute_id        |
| post.admin.delete.attribute         | (int)attribute_id        |
| pre.admin.add.attribute.group       | -                        |
| post.admin.add.attribute.group      | (int)attribute_group_id  |
| pre.admin.edit.attribute.group      | -                        |
| post.admin.edit.attribute.group     | (int)attribute_group_id  |
| pre.admin.delete.attribute.group    | (int)attribute_group_id  |
| post.admin.delete.attribute.group   | (int)attribute_group_id  |

#### Products, Categories, Options, Downloads
| Event name                          | Params                   |
| ------------------------------------|:------------------------:|
| pre.admin.add.product               |                          |
| post.admin.add.product              | (int)product_id          |
| pre.admin.edit.product              |                          |
| post.admin.edit.product             | (int)product_id          |
| pre.admin.delete.product            | (int)product_id          |
| post.admin.delete.product           | (int)product_id          |
| pre.admin.add.category              |                          |
| post.admin.add.category             | (int)category_id         |
| pre.admin.edit.category             |                          |
| post.admin.edit.category            | (int)category_id         |
| pre.admin.delete.category           | (int)category_id         |
| post.admin.delete.category          | (int)category_id         |
| pre.admin.add.option                |                          |
| post.admin.add.option               | (int)option_id           |
| pre.admin.edit.option               |                          |
| post.admin.edit.option              | (int)option_id           |
| pre.admin.delete.option             | (int)option_id           |
| post.admin.delete.option            | (int)option_id           |
| pre.admin.add.download              |                          |
| post.admin.add.download             | (int)download_id         |
| pre.admin.edit.download             |                          |
| post.admin.edit.download            | (int)download_id         |
| pre.admin.delete.download           | (int)download_id         |
| post.admin.delete.download          | (int)download_id         |

#### Information, Banners and Layouts
| Event name                          | Params                   |
| ------------------------------------|:------------------------:|
| pre.admin.add.information           |                          |
| post.admin.add.information          | (int)information_id      |
| pre.admin.edit.information          |                          |
| post.admin.edit.information         | (int)information_id      |
| pre.admin.delete.information        | (int)information_id      |
| post.admin.delete.information       | (int)information_id      |
| pre.admin.add.banner                |                          |
| post.admin.add.banner               | (int)banner_id           |
| pre.admin.edit.banner               |                          |
| post.admin.edit.banner              | (int)banner_id           |
| pre.admin.delete.banner             | (int)banner_id           |
| post.admin.delete.banner            | (int)banner_id           |
| pre.admin.add.layout                |                          |
| post.admin.add.layout               | (int)layout_id           |
| pre.admin.edit.layout               |                          |
| post.admin.edit.layout              | (int)layout_id           |
| pre.admin.delete.layout             | (int)layout_id           |
| post.admin.delete.layout            | (int)layout_id           |

#### Current Events
| Event name            | Params (array)           |
| ----------------------|:------------------------:|
| admin_add_filter           | filter_id                |
| admin_edit_filter          | -                        |
| admin_delete_filter        | filter_id                |
| admin_add_review           | review_id                |
| admin_edit_review          | -                        |
| admin_delete_review        | review_id                |
| admin_add_profile          | profile_id               |
| admin_edit_profile         | -                        |
| admin_delete_profile       | profile_id               |
| admin_add_manufacturer     | manufacturer_id          |
| admin_edit_manufacturer    | -                        |
| admin_delete_manufacturer  | manufacturer_id          |
| admin_add_affiliate        | affiliate_id             |
| admin_edit_affiliate       | -                        |
| admin_delete_affiliate     | affiliate_id             |
| admin_approve_affiliate    | -                        |
| admin_add_affiliate_transaction | affiliate_transaction_id                 |
| admin_delete_affiliate_transaction | affiliate_transaction_id              |
| admin_add_store            | store_id                 |
| admin_edit_store           | -                        |
| admin_delete_store         | store_id                 |
| admin_add_coupon           | coupon_id                |
| admin_edit_coupon          | -                        |
| admin_delete_coupon        | coupon_id                |
| admin_add_marketing        | marketing_id             |
| admin_edit_marketing       | -                        |
| admin_delete_marketing     | marketing_id             |
| admin_backup               | -                        |
| customer_logout            |                          |
| customer_login             |                          |
| customer_add               | customer_id              |
| customer_edit              |                          |
| customer_edit_password     |                          |
| customer_edit_newsletter   |                          |
| customer_add_address       | address_id               |
| customer_delete_address    |                          |
| return_add                 | return_id                |
| review_add                 | review_id                |
| affiliate_add              | affiliate_id             |
| affiliate_add_transaction  | affiliate_transaction_id |
| affiliate_edit             |                          |
| affiliate_edit_payment     |                          |
| affiliate_edit_password    |                          |
| add_order                  | order_id                 |
| edit_order                 |                          |
| delete_order               |                          |
| confirm_order              |                          |
| order_update               |                          |
| order_history_add          |                          |