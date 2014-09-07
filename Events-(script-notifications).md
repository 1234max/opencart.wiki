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


#### Products, Attributes, Categories, Options, Downloads
| Event name                          | Params                   |
| ------------------------------------|:------------------------:|
| pre.admin.add.product               | (array)data              |
| post.admin.add.product              | (int)product_id          |
| pre.admin.edit.product              | (array)data              |
| post.admin.edit.product             | (int)product_id          |
| pre.admin.delete.product            | (int)product_id          |
| post.admin.delete.product           | (int)product_id          |
| pre.admin.add.attribute             | (array)data              |
| post.admin.add.attribute            | (int)attribute_id        |
| pre.admin.edit.attribute            | (array)data              |
| post.admin.edit.attribute           | (int)attribute_id        |
| pre.admin.delete.attribute          | (int)attribute_id        |
| post.admin.delete.attribute         | (int)attribute_id        |
| pre.admin.add.attribute.group       | (array)data              |
| post.admin.add.attribute.group      | (int)attribute_group_id  |
| pre.admin.edit.attribute.group      | (array)data              |
| post.admin.edit.attribute.group     | (int)attribute_group_id  |
| pre.admin.delete.attribute.group    | (int)attribute_group_id  |
| post.admin.delete.attribute.group   | (int)attribute_group_id  |
| pre.admin.add.category              | (array)data              |
| post.admin.add.category             | (int)category_id         |
| pre.admin.edit.category             | (array)data              |
| post.admin.edit.category            | (int)category_id         |
| pre.admin.delete.category           | (int)category_id         |
| post.admin.delete.category          | (int)category_id         |
| pre.admin.add.option                | (array)data              |
| post.admin.add.option               | (int)option_id           |
| pre.admin.edit.option               | (array)data              |
| post.admin.edit.option              | (int)option_id           |
| pre.admin.delete.option             | (int)option_id           |
| post.admin.delete.option            | (int)option_id           |
| pre.admin.add.download              | (array)data              |
| post.admin.add.download             | (int)download_id         |
| pre.admin.edit.download             | (array)data              |
| post.admin.edit.download            | (int)download_id         |
| pre.admin.delete.download           | (int)download_id         |
| post.admin.delete.download          | (int)download_id         |

#### Information, Banners and Layouts
| Event name                          | Params                   |
| ------------------------------------|:------------------------:|
| pre.admin.add.information               | (array)data              |
| post.admin.add.information              | (int)information_id      |
| pre.admin.edit.information              | (array)data              |
| post.admin.edit.information             | (int)information_id      |
| pre.admin.delete.information            | (int)information_id      |
| post.admin.delete.information           | (int)information_id      |
| pre.admin.add.banner                    | (array)data              |
| post.admin.add.banner                   | (int)banner_id           |
| pre.admin.edit.banner                   | (array)data              |
| post.admin.edit.banner                  | (int)banner_id           |
| pre.admin.delete.banner                 | (int)banner_id           |
| post.admin.delete.banner                | (int)banner_id           |
| pre.admin.add.layout                    | (array)data              |
| post.admin.add.layout                   | (int)layout_id           |
| pre.admin.edit.layout                   | (array)data              |
| post.admin.edit.layout                  | (int)layout_id           |
| pre.admin.delete.layout                 | (int)layout_id           |
| post.admin.delete.layout                | (int)layout_id           |

#### Filters
| Event name                          | Params                   |
| ------------------------------------|:------------------------:|
| pre.admin.add.filter                    |                          |
| post.admin.add.filter                   | (int)filter_id           |
| pre.admin.edit.filter                   |                          |
| post.admin.edit.filter                  | (int)filter_id           |
| pre.admin.delete.filter                 | (int)filter_id           |
| post.admin.delete.filter                | (int)filter_id           |

#### Manufacturers
| Event name                          | Params                   |
| ------------------------------------|:------------------------:|
| pre.admin.add.manufacturer              |                          |
| post.admin.add.manufacturer             | (int)manufacturer_id     |
| pre.admin.edit.manufacturer             |                          |
| post.admin.edit.manufacturer            | (int)manufacturer_id     |
| pre.admin.delete.manufacturer           | (int)manufacturer_id     |
| post.admin.delete.manufacturer          | (int)manufacturer_id     |

#### Recurring profiles
| Event name                          | Params                   |
| ------------------------------------|:------------------------:|
| pre.admin.add.recurring                 | (array)data              |
| post.admin.add.recurring                | (int)recurring_id        |
| pre.admin.edit.recurring                | (array)data              |
| post.admin.edit.recurring               | (int)recurring_id        |
| pre.admin.delete.recurring              | (int)recurring_id        |
| post.admin.delete.recurring             | (int)recurring_id        |

#### Reviews
| Event name                          | Params                   |
| ------------------------------------|:------------------------:|
| pre.admin.add.review                    | (array)data              |
| post.admin.add.review                   | (int)review_id           |
| pre.admin.edit.review                   | (array)data              |
| post.admin.edit.review                  | (int)review_id           |
| pre.admin.delete.review                 | (int)review_id           |
| post.admin.delete.review                | (int)review_id           |

#### Marketing
| Event name                          | Params                   |
| ------------------------------------|:------------------------:|
| pre.admin.add.marketing                 |                          |
| post.admin.add.marketing                | (int)marketing_id        |
| pre.admin.edit.marketing                |                          |
| post.admin.edit.marketing               | (int)marketing_id        |
| pre.admin.delete.marketing              | (int)marketing_id        |
| post.admin.delete.marketing             | (int)marketing_id        |

#### Coupons
| Event name                          | Params                   |
| ------------------------------------|:------------------------:|
| pre.admin.add.coupon                    | (array)data              |
| post.admin.add.coupon                   | (int)coupon_id           |
| pre.admin.edit.coupon                   | (array)data              |
| post.admin.edit.coupon                  | (int)coupon_id           |
| pre.admin.delete.coupon                 | (int)coupon_id           |
| post.admin.delete.coupon                | (int)coupon_id           |

#### Stores and backups
| Event name                          | Params                   |
| ------------------------------------|:------------------------:|
| pre.admin.add.store                     |                          |
| post.admin.add.store                    | (int)store_id            |
| pre.admin.edit.store                    |                          |
| post.admin.edit.store                   | (int)store_id            |
| pre.admin.delete.store                  | (int)store_id            |
| post.admin.delete.store                 | (int)store_id            |
| pre.admin.backup                        | (array)tables            |
| post.admin.backup                       |                          |

#### Affiliates
| Event name                          | Params                   |
| ------------------------------------|:------------------------:|
| pre.admin.add.affiliate                 | (array)data              |
| post.admin.add.affiliate                | (int)affiliate_id        |
| pre.admin.edit.affiliate                | (array)data              |
| post.admin.edit.affiliate               | (int)affiliate_id        |
| pre.admin.delete.affiliate              | (int)affiliate_id        |
| post.admin.delete.affiliate             | (int)affiliate_id        |
| pre.admin.approve.affiliate             | (int)affiliate_id        |
| post.admin.approve.affiliate            | (int)affiliate_id        |
| pre.admin.add.affiliate.transaction     | (int)affiliate_id        |
| post.admin.add.affiliate.transaction    | (int)affiliate_transaction_id |
| pre.admin.delete.affiliate.transaction  | (int)order_id            |
| post.admin.delete.affiliate.transaction | (int)order_id            |

#### Customer Events
| Event name                     | Params                   |
| -------------------------------|:------------------------:|
| pre.customer.logout            |                          |
| post.customer.logout           |                          |
| pre.customer.login             |                          |
| post.customer.login            |                          |
| pre.customer.add               | (array)data              |
| post.customer.add              | (int)customer_id         |
| pre.customer.edit              | (array)data              |
| post.customer.edit             | (int)customer_id         |
| pre.customer_edit_password     |                          |
| post.customer.edit.password    |                          |
| pre.customer.edit_newsletter   |                          |
| pre.customer.edit_newsletter   |                          |
| pre.customer.add.address       | (array)data              |
| post.customer.add.address      | (int)address_id          |
| pre.customer.edit.address      | (array)data              |
| post.customer.edit.address     | (int)address_id          |
| pre.customer.delete.address    | (int)address_id          |
| post.customer.delete.address   | (int)address_id          |
| pre.return.add                 | (array)data              |
| post.return.add                | (int)return_id           |
| pre.review.add                 | (array)data              |
| post.review.add                | (int)review_id           |

#### Customer Affiliate Events
| Event name                     | Params                   |
| -------------------------------|:------------------------:|
| pre.affiliate.add              | (array)data              |
| post.affiliate.add             | (int)affiliate_id        |
| pre.affiliate.edit             | (array)data              |
| post.affiliate.edit            | (int)affiliate_id        |
| pre.affiliate.edit.payment     | (array)data              |
| post.affiliate.edit.payment    | (int)affiliate_id        |
| pre.affiliate.edit.password    | (int)affiliate_id        |
| post.affiliate.edit.password   | (int)affiliate_id        |
| pre.affiliate.add.transaction  | (array)data              |
| post.affiliate.add.transaction | (int)affiliate_transaction_id |

#### Order Events
| Event name                     | Params                   |
| -------------------------------|:------------------------:|
| pre.order.add                  | (array)data              |
| post.order.add                 | (int)order_id            |
| pre.order.edit                 | (array)data              |
| post.order.edit                | (int)order_id            |
| pre.order.delete               | (int)order_id            |
| post.order.delete              | (int)order_id            |
| pre.order.history.add          | (int)order_id            |
| post.order.history.add         | (int)order_id            |