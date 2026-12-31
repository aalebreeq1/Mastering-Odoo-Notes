# Mastering Odoo Development Course Note 

## Table of Contents

- [Creating Module Using CLI](#creating-module-using-cli)
- [Data Types](#data-types-available-in-odoo)
- [Relational Fields](#relational-fields)
- [Python Fields Attribute](#python-fields-attribute)
- [Odoo Security](#odoo-security)
- [Menus](#menus)
- [Views](#views)
- [Onchange](#onchange)
- [Computed Fields](#computed-fields)
- [Constraints](#constraints)
- [Search Functions](#search-function)
- [Extending Model](#extending-model)
- [XPath](#xpath)
- [QWeb Reports](#qweb-reports)
- [Basic Report Template](#basic-report-template)
- [Data Type Conversion](#data-type-conversion-functions)
- [Accessing Data Type Values](#accessing-different-data-type-values)
- [URLs Functions](#urls-functions)
- [OWL](#owl-lib)
    - [File Structure](#file-structure)
    - [Manifest](#manifest)
    - [Imports](#important-imports)
    - [Component](#defining-a-component)
    - [State](#usestate)
    - [XML Template](#xml-template)
    - [Template Directives](#template-directives)
    - [Lifecycle Hooks](#lifecycle-hooks)
    - [Props](#props)
    - [Services](#services)
    - [ORM Service](#orm-service)
    - [RPC](#rpc)
    - [Registry](#registry)
    - [Client Action](#client-action)
    - [Custom Field Widget](#custom-field-widget)
    - [Patching](#patching)
    - [Template Inheritance](#template-inheritance)
    - [Debugging](#debugging-owl)
- [Odoo ORM](#odoo-orm)
- [CRUD Operations](#crud-operations)
- [Recordset Operations](#recordset-operations)
- [Recordset Set Operations](#recordset-set-operations)
- [Python Functions with Recordsets](#python-functions-with-recordsets)
- [ORM Methods Comparison](#orm-methods-comparison)
- [Common ORM Comparisons](#common-orm-comparisons)
- [Odoo Environment](#odoo-environment)
- [Context](#context)
- [Environment Modification Methods](#environment-modification-methods)
- [Environment Methods Comparison](#environment-methods-comparison)
- [Model Types](#model-types)
- [Model Attributes](#model-attributes)
- [Model Inheritance](#model-inheritance)
- [Method Overriding](#method-overriding)
- [Overriding CRUD Methods](#overriding-crud-methods)
- [Common Mistakes in Method Overriding](#common-mistakes-in-method-overriding)
## Data Types Available in odoo

### Char
```python
name = fields.Char()
```
### Integer
```python
age = fields.Integer()
```
### Float
```python
amount = fields.Float()
```
### Text
```python
details = fields.Text()
```
### Boolean
```python
active = fields.Boolean()
```
### Html
```python
description = fields.Html()
```
### Date
```python
dob = fields.Date()
```
### Datetime
```python
timestamp=fields.Datetime()
```
### Binary (used for attachemnt)
```python
binary = fields.Binary()
```
### Select
```python
state= fields.Selection([
    ("new","New"),
    ("draft","Draft")
])
```
## Relational Fields
we will take an order for exaample

```python
# order model               comodel   , inverse name
item_ids = fields.One2many('order.item','order_id')
tags = fields.Many2many('order.tag')

# order items model
order_id = fields.Many2one('order')

#tags
name= fields.char()
```
## python fields attribute

### tracking
if it true it will post any changes that performed on field value in the chatter its supported by all data type except HTML fields
``` python 
test = fields.Char(string="test", tracking=True)
```
### readonly
``` python 
test = fields.Char(string="test", readonly=True)
```
### groups
``` python 
test = fields.Char(string="test", groups="base.user_groups")
```

## Odoo Security
There are three main components of security in Odoo:

1. Groups: Define user roles.
2. Access Rights (ACL): Control model-level permissions.
3. Record Rules: Control record-level permissions.

### 1- Groups
Groups are defined in security/security.xml.
#### Creating a category
```xml
<record id="my_app_category" model="ir.module.category">
    <field name="name">My Application</field>
    <field name="description">My category</field>
    <field name="sequence">10</field>
</record>
```
#### Creating a group (Odoo 18 and earlier)
```xml
<record id="my_app_user_group" model="res.groups">
    <field name="name">User</field>
    <field name="category_id" ref="my_app_category"/>
    <field name="implied_ids" eval="[(4, ref('base.group_user'))]"/>
</record>
```
#### Creating a privilege (Odoo 19)
```xml
<record id="my_app_privilege" model="res.groups.privilege">
    <field name="name">My Application</field>
    <field name="category_id" ref="my_app_category"/>
</record>
```
#### Creating a group (Odoo 19)
```xml
<record id="my_app_user_group" model="res.groups">
    <field name="name">User</field>
    <field name="privilege_id" ref="my_app_privilege"/>
    <field name="implied_ids" eval="[(4, ref('base.group_user'))]"/>
</record>
```
Note: implied_ids is used to inherit other groups and their permissions.
### 2- Access Rights (ACL)
Access rights determine what operations users can perform on a model.
They are defined in security/ir.model.access.csv.
```csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_my_app_user,my.app.user,model_my_app,my_app_user_group,1,1,1,0
```
| Permission | Description |
|---|---|
| perm_read | Read records |
| perm_write | Update records |
| perm_create | Create records |
| perm_unlink | Delete records |

- 1: Permission granted.
- 0: Permission not granted.
### 3- Record Rules
Record rules determine which records users can access.
They are defined in security/record_rules.xml.
#### Allow users to access their own records
```xml
<record id="my_app_user_rule" model="ir.rule">
    <field name="name">Own Records Only</field>
    <field name="model_id" ref="model_my_app"/>
    <field name="groups" eval="[(4, ref('my_app_user_group'))]"/>
    <field name="domain_force">[('user_id', '=', user.id)]</field>
    <field name="perm_read" eval="True"/>
    <field name="perm_write" eval="True"/>
    <field name="perm_create" eval="True"/>
    <field name="perm_unlink" eval="True"/>
</record>
```
#### Common record rule domains

| Domain | Description |
|---|---|
| `[('user_id', '=', user.id)]` | Assigned records |
| `[('create_uid', '=', user.id)]` | Created records |
| `[('company_id', 'in', company_ids)]` | Enabled companies' records |
| `[(1, '=', 1)]` | All records |
| `[(1, '=', 0)]` | No records |

Note: False in record rule permissions means the rule is not applied to that operation, not that the operation is denied.

## menus
### Parent Menu
``` xml
<menuitem name="parent" id="test"/>
```
### Chlid Menu
```xml
<menuitem name="chlid" id="test_1" parent="test" group="base_user" action="open_test_View">
```

## Views

### View Action
```xml
<record model='ir.action.act_window' id='open_test_View'>
<field name="name">Testing</field>
<field name="res_model">ticket.category</field>
<field name="view_mode">list,form</field>
</record>
```
### Type of Views

1. Form
    ```xml
    <record model="ir.ui.view" id="test.form">
        <field name="name">test view</field>
        <field name="model">ticket.category</field>
        <field name="arch" type="xml">
            <form>
                <field name="name"/>
                <field name="value1"/>
                <field name="value2"/>
            </form>
        </field>
    </record>
    ```
2. List (tree)
    ```xml
    <record model="ir.ui.view" id="test.list">
        <field name="name">test view</field>
        <field name="model">ticket.category</field>
        <field name="arch" type="xml">
            <list>
                <field name="name"/>
                <field name="value1"/>
                <field name="value2"/>
            </list>
        </field>
    </record>
    ```
3. Search
4. Kanaban 
5. Gantt
6. Map
7. Graph
8. Calendar
9. Pivot
10. Activity

### View Fields Attribute

#### invisible
```xml
<field name="test" invisible='1'/>
```
#### readonly
```xml
<field name="test" readonly="1"/>
```
#### optional
```xml
<field name="test" optional="show"/>
<!-- or -->
<field name="test" optional="hide"/>
```
#### groups
```xml
<field name="test" groups="base.group_user"/>
```
#### Domain
```xml
<field name="test" domain="[('user_id', '=','True')]"/>
```
#### Options
```xml
<field name="test"/>
```
#### Class
they are other class but this is an example
```xml
<field name="test" class ="o_force_ltr"/>
```
#### widget
there is multiple widget available
1. many2one_avatar_user
    ```xml
    <field name="test" widget="many2one_avatar_user"/>
    ```
2. priority
    ```xml
    <field name="test" widget="priority"/>
    ```
3. list_activity
    ```xml
    <field name="test" widget="list_activity"/>
    ```
4. remaining_days
    ```xml
    <field name="test" widget="remaining_days"/>
    ```
5. monetary
    ```xml
    <field name="test" widget="monetary"/>
    ```
6. many2many_tags
    ```xml
    <field name="test" widget="many2many_tags"/>
    ```
#### sum 
it will return the sum of all records
```xml
<field name="test" sum="total"/>
```
### Chatter
the chatter only appears in form view
and the modle must inherit from 
```python 
_inherit=['mail.thread', 'mail.activity.mixin']
```
and in the form view at the end after </sheet> add:
```xml
<chatter>
    <field name="message_follower_ids" />
    <field name="activity_ids" />
    <field name="message_ids" />
</chatter>
```
## onchange
it changes a value of something based on the change in other fields
```python
@api.onchange('co1')
def on_change_value(self):
    self.result = self.co1 + self.co2
```
## computed fields
its used to set value to specific fields
```python 
@api.depends("dob")
def _calculate_age(self):
    for record in self:
        if record.dob:
            record.age = fields.context.today().year - record.dob           
```
## constraints
There is two type of constraints

### 1. SQL constraintss (its DB level)
in v19+ its called 'Models.Constraints'
``` python
_check_valid_grade = models.Constraint(
    'CHECK(grade >= 0 AND grade <= 100)',
    'The grade must be between 0 and 100!',
)
```
in v18 and older its _sql_constraints
```python
_sql_constraints= [("_check_valid_grade"),("CHECK(grade >= 0 AND grade <= 100)","The grade must be between 0 and 100!")]
```
### 2. python constraints (its Python level)
```python
@api.constrains('check_in', 'check_out')
def _check_times(self):
    for record in self:
        if record.check_in and record.check_out:
            if record.check_out <= record.check_in:
                raise ValidationError("Check Out time must be after Check In")
```
## search function 
There is four type of search function in odoo:

### 1.search()
Purpose: Find record mtaching domain 
Return Type: Recordset
``` python
employees = self.env['hr.employee'].search(domain=[('active', '=', True)]offset=2,limit=3,order='id desc')
```
### 2.search_count()
Purpose: Count records matching a domain
Return Type: Integer
``` python
employees_count = self.env['hr.employee'].search_count(domain=[('active', '=', True)],limit=100)
```
### 3.search_read()
Purpose: Find records and retrieve their field values
Return Type: List of dictionaries
``` python
employees = self.env['hr.employee'].search_read(domain=[('active', '=', True)],fields=['name', 'department_id', 'work_email'],offset=2,limit=3,order='id desc')
```
### 4. search_fetch()
Purpose: Find records and preload fields
Return Type: Recordset
``` python
employees = self.env['hr.employee'].search_fetch(domain=[('active', '=', True)],field_names=['name', 'work_email'],offset=2,limit=3,order='id desc')
```

## Extending model 
### step one: find the model name that you want to extend 
there is there way to find the model name 
1. from the URL there is model=
2. from the metadata in the debug tools
3. form the view form in the debug tools 

### step two: make an new custom module 
1. inhert the targeted model in the new module 
    ``` python
    _inherit='stock.move'
    ```
2. inhert the view
    to get the inherit_id go to debug -> Edit View: -> external_id
    example of inherit view
    ``` xml
    <odoo>
    <record id="unique_id" model="ir.ui.view">
        <field name="name">extended.model</field>
        <field name="model">stock.move</field>
        <field name="inherit_id" ref="base.stock_move_form"/>
        <field name="arch" type="xml">
            <form>
            </form>
        </field>
    </record>
    </odoo>
    ```

## xpath
XPath is used to extend and modify existing views in Odoo without modifying the original view.

Possible position values:
1. after
2. before
3. inside
4. replace
5. attributes
6. move

### Adding new field after existing field
```xml
<xpath expr="//field[@name='targeted_field_name']" position="after">
    <field name="testing_field"/>
</xpath>
```
### Adding new field before existing field
```xml
<xpath expr="//field[@name='targeted_field_name']" position="before">
    <field name="testing_field"/>
</xpath>
```
### Adding new field inside existing group
```xml
<xpath expr="//group[@name='existing_group']" position="inside">
    <field name="testing_field"/>
</xpath>
```
### Replacing existing field with another field
```xml
<xpath expr="//field[@name='targeted_field_name']" position="replace">
    <field name="testing_field"/>
</xpath>
```
### Removing existing field from the view
```xml
<xpath expr="//field[@name='targeted_field_name']" position="replace"/>
```
### Updating existing field attributes
```xml
<xpath expr="//field[@name='targeted_field_name']" position="attributes">
    <attribute name="required">True</attribute>
    <attribute name="readonly">False</attribute>
    <attribute name="string">New Label</attribute>
</xpath>
```
### Updating existing group attributes
```xml
<xpath expr="//group[@name='existing_group']" position="attributes">
    <attribute name="string">Personal Info</attribute>
</xpath>
```
### Updating existing group attributes using its position
```xml
<xpath expr="//form/sheet/group[1]/group[2]" position="attributes">
    <attribute name="string">Personal Info</attribute>
</xpath>
```
### Removing existing field attribute
```xml
<xpath expr="//field[@name='targeted_field_name']" position="attributes">
    <attribute name="readonly"/>
</xpath>
```
### Moving existing field after another field
```xml
<xpath expr="//field[@name='targeted_field_name']" position="after">
    <xpath expr="//field[@name='testing_field']" position="move"/>
</xpath>
```
### Moving existing field before another field
```xml
<xpath expr="//field[@name='targeted_field_name']" position="before">
    <xpath expr="//field[@name='testing_field']" position="move"/>
</xpath>
```
### Moving existing field inside another group
```xml
<xpath expr="//group[@name='existing_group']" position="inside">
    <xpath expr="//field[@name='testing_field']" position="move"/>
</xpath>
```
### Common XPath expressions
| Expression | Description |
|---|---|
| `//field[@name='name']` | Target a field by name |
| `//group[@name='info']` | Target a group by name |
| `//page[@name='details']` | Target a notebook page |
| `//button[@name='action_confirm']` | Target a button |
| `//notebook` | Target a notebook |
| `//form/sheet/group` | Target a group using its path |
| `//group[1]` | Target the first group among its siblings |
| `//group[last()]` | Target the last group among its siblings |
| `//field[@name='name']/..` | Target the parent of a field |
| `(//field[@name='name'])[2]` | Target the second occurrence of a field |

## Qweb Reports
### Reports Actions
there is two type of report:
1. pdf
2. html
``` xml
<record id="testing_report" model="it.actions.report">
    <field name="name">Testing</field>
    <field name="model">stock.move</field>
    <field name="report_type">qweb-pdf</field>
    <field name="report_name">testing.report_view</field>
    <field name="report_file">testing.report_view</field>
    <field name="binding_model_id" ref="model_stock_stock"/>
    <field name="binding_type">report</field>
</record>
```
## basic report template
``` xml
<template id="testing_report_view">
    <t t-call="web.html_container">
        <t t-foreach="docs" t-as="stock">
            <t to-call="web.internal_layout">
            <!-- here is the custom items -->
                <div>
                <h1>testing report</h1>
                <p> this report tis design for learning purposes</p>
                <p>Author: <span t-field="stock.user_id"></span></p>
                <p>Start date: <span t-field="stock.start_date"></span></p>
                <p>End Date: <span t-field="stock.end_date"></span></p>
                </div>
            <!-- end of custom items -->
            </t>
        </t>
    </t>
</template>
```

## Data Type Conversion Functions:

### decode()
convert bytes into string 

``` python
# Bytes
raw = b'{"name": "Abdulla"}'

# Convert to string
text = raw.decode("utf-8")

# Result: str
# '{"name": "Abdulla"}'
```

### encode()
convert string into bytes
``` python
# String
raw = '{"name": "Abdulla"}'

# Convert to bytes
text = raw.encode("utf-8")

# Result: bytes
# b'{"name": "Abdulla"}'
```
### json.loads()
Converts a JSON string into a Python object.

``` python
import json

# JSON string
raw = '{"name": "Abdulla"}'

# Convert to dictionary
data = json.loads(raw)

# Result: dict
# {"name": "Abdulla"}
```
### json.dumps()
Converts a Python object into a JSON string.

```pyhton
import json

# Dictionary
raw = {"name": "Abdulla"}

# Convert to JSON string
text = json.dumps(raw)

# Result: str
# '{"name": "Abdulla"}'
```
## accessing different data type values:

### dictonary (object)
``` python
header.get("direction") 
# direction is the key
```
### Selection
``` python 
self._fields["method"].get_values(self.env)
```

## URLs functions

### urlsplit()
``` python
from urllib.parse import urlsplit

url = "https://example.com:443/api/orders?id=100#details"

parsed_url = urlsplit(url)
```
![alt text](image.png)

## OWL lib

OWL stands for Odoo Web Library.
Its a JavaScript framework used to develop dynamic user interfaces in Odoo.

An OWL component normally consists of:
1. JS: handles the logic
2. XML: handles the structure of the UI
3. SCSS: handles the styling

### File Structure

```plain
module_name/
    static/
        src/
            components/
                counter/
                    counter.js
                    counter.xml
                    counter.scss
    views/
        counter_views.xml
    __manifest__.py
```

### Manifest

Add the static files to assets in the manifest.

```python
'depends': ['web'],

'data': [
    'views/counter_views.xml',
],

'assets': {
    'web.assets_backend': [
        'module_name/static/src/components/*/*.js',
        'module_name/static/src/components/*/*.xml',
        'module_name/static/src/components/*/*.scss',
    ],
},
```

Common asset bundles:

| Bundle | Purpose |
|---|---|
| web.assets_backend | Odoo backend UI |
| web.assets_frontend | Website UI |

### Important Imports

```js
import { Component, useState } from "@odoo/owl";
import { registry } from "@web/core/registry";
import { useService } from "@web/core/utils/hooks";
```

| Import | Purpose |
|---|---|
| Component | Create an OWL component |
| useState | Manage reactive data |
| registry | Register components and widgets |
| useService | Access Odoo services |

### Defining a Component

```js
/** @odoo-module **/

import { Component, useState } from "@odoo/owl";

export class Counter extends Component {
    static template = "module_name.Counter";

    setup() {
        this.state = useState({ value: 0 });
    }

    increment() {
        this.state.value++;
    }
}
```

#### setup()

Its used to initialize the component, define state, access services and register hooks.

Its recommended to use setup() instead of overriding the constructor in OWL components.

#### static template

Its used to connect the JS component with its XML template.

```js
static template = "module_name.Counter";
```

The name must match t-name in the XML file.

### useState

Its used to store reactive data.

When a value in the state used by the template changes, OWL updates the UI automatically.

```js
setup() {
    this.state = useState({
        count: 0,
        name: "",
        records: [],
        loading: false,
    });
}
```

Accessing a value:

```js
this.state.count
```

Updating a value:

```js
this.state.count = 10;
```

Adding an item to an array:

```js
this.state.records.push({
    id: 1,
    name: "Testing",
});
```

### XML Template

```xml
<?xml version="1.0" encoding="UTF-8"?>
<templates xml:space="preserve">
    <t t-name="module_name.Counter">
        <div>
            <h1>Counter</h1>

            <span t-esc="state.value"/>

            <button class="btn btn-primary"
                    t-on-click="increment">
                Increase
            </button>
        </div>
    </t>
</templates>
```

### Template Directives

#### t-esc

Its used to display a value as escaped text.

```xml
<span t-esc="state.name"/>
```

#### t-if

Display an element based on a condition.

```xml
<div t-if="state.loading">
    Loading...
</div>
```

#### t-elif and t-else

```xml
<span t-if="state.count > 0">Positive</span>
<span t-elif="state.count === 0">Zero</span>
<span t-else="">Negative</span>
```

#### t-foreach

Its used to loop through an array.

```xml
<t t-foreach="state.records" t-as="record" t-key="record.id">
    <div>
        <span t-esc="record.name"/>
    </div>
</t>
```

t-key is used to uniquely identify each item in the loop.

#### t-on-click

Its used to call a JS function when clicking on an element.

```xml
<button t-on-click="increment">
    Increase
</button>
```

Passing a value to a function:

```xml
<button t-on-click="() => this.openRecord(record.id)">
    Open
</button>
```

#### t-model

Its used to bind an input value with the state.

```xml
<input type="text" t-model="state.name"/>
```

Any changes to the input will update state.name.

#### t-att

Its used to set an attribute dynamically.

```xml
<button t-att-disabled="state.loading">
    Confirm
</button>
```

#### t-att-class

Its used to set a class based on a condition.

```xml
<span t-att-class="{'text-success': state.count > 0}">
    Count
</span>
```

#### t-set

Its used to declare a variable inside the template.

```xml
<t t-set="total" t-value="state.count * 2"/>
<span t-esc="total"/>
```

#### t-call

Its used to render another template.

```xml
<t t-call="module_name.OtherTemplate"/>
```

### Lifecycle Hooks

Lifecycle hooks are functions that execute at different stages of the component lifecycle.

```js
import {
    Component,
    onWillStart,
    onMounted,
    onWillUnmount,
    onWillDestroy,
    onWillUpdateProps,
    onPatched,
} from "@odoo/owl";
```

| Hook | When it executes |
|---|---|
| setup() | When the component is initialized |
| onWillStart | Before the first rendering |
| onMounted | After the component is added to the DOM |
| onWillUpdateProps | Before receiving updated props |
| onPatched | After updating the DOM |
| onWillUnmount | Before removing the component from the DOM |
| onWillDestroy | Before the component is destroyed |

Example:

```js
setup() {
    onWillStart(async () => {
        await this.loadData();
    });

    onMounted(() => {
        console.log("Component mounted");
    });
}
```

onWillStart is normally used to retrieve data before displaying the component.

### Props

Props are used to pass data from a parent component to a child component.

#### Child Component

```js
export class ChildComponent extends Component {
    static template = "module_name.ChildComponent";

    static props = {
        name: String,
        count: Number,
    };
}
```

Child XML:

```xml
<t t-name="module_name.ChildComponent">
    <div>
        <span t-esc="props.name"/>
        <span t-esc="props.count"/>
    </div>
</t>
```

#### Parent Component

Register the child component in the parent.

```js
static components = { ChildComponent };
```

Parent XML:

```xml
<ChildComponent
    name="state.name"
    count="state.count"
/>
```

#### State vs Props

| State | Props |
|---|---|
| Data owned by the component | Data received from another component |
| Can be updated by the component | Should not be modified by the child |
| Defined using useState | Defined using static props |

### Services

Services provide reusable functionality that can be accessed from OWL components.

```js
import { useService } from "@web/core/utils/hooks";

setup() {
    this.orm = useService("orm");
    this.action = useService("action");
    this.notification = useService("notification");
    this.dialog = useService("dialog");
}
```

| Service | Purpose |
|---|---|
| orm | Interact with Odoo models |
| action | Execute Odoo actions |
| notification | Display notifications |
| dialog | Open dialog boxes |

#### Notification Service

```js
this.notification.add("Record created successfully", {
    type: "success",
});
```

Notification types:
1. success
2. danger
3. warning
4. info

#### Action Service

Its used to open records, views and execute actions.

```js
this.action.doAction({
    type: "ir.actions.act_window",
    name: "Contacts",
    res_model: "res.partner",
    views: [[false, "list"], [false, "form"]],
    target: "current",
});
```

Opening a specific record:

```js
this.action.doAction({
    type: "ir.actions.act_window",
    res_model: "res.partner",
    res_id: 10,
    views: [[false, "form"]],
    target: "current",
});
```

### ORM Service

Its used to access Odoo models from JavaScript.

```js
setup() {
    this.orm = useService("orm");
}
```

#### search()

Return Type: Array of record IDs

```js
const ids = await this.orm.search(
    "res.partner",
    [["active", "=", true]]
);
```

#### searchRead()

Return Type: Array of objects containing field values

```js
const records = await this.orm.searchRead(
    "res.partner",
    [["active", "=", true]],
    ["name", "email"],
    { limit: 10 }
);
```

#### searchCount()

Return Type: Integer

```js
const count = await this.orm.searchCount(
    "res.partner",
    [["active", "=", true]]
);
```

#### read()

Retrieve specific fields from records using their IDs.

```js
const records = await this.orm.read(
    "res.partner",
    [10, 20],
    ["name", "email"]
);
```

#### create()

Return Type: Array of created record IDs

```js
const ids = await this.orm.create(
    "res.partner",
    [{ name: "Testing" }]
);
```

#### write()

Update existing records.

```js
await this.orm.write(
    "res.partner",
    [10],
    { name: "Updated Name" }
);
```

#### unlink()

Delete records.

```js
await this.orm.unlink(
    "res.partner",
    [10]
);
```

#### call()

Its used to call a Python model method from JS.

```js
await this.orm.call(
    "sale.order",
    "action_confirm",
    [[10]]
);
```

The parameters are:
1. Model name
2. Method name
3. Positional arguments
4. Keyword arguments (optional)

Note: Private Python methods starting with _ cannot
be called directly through ORM RPC.

#### Loading Data into State

```js
setup() {
    this.orm = useService("orm");

    this.state = useState({
        records: [],
    });

    onWillStart(async () => {
        await this.loadData();
    });
}

async loadData() {
    this.state.records = await this.orm.searchRead(
        "res.partner",
        [],
        ["name", "email"],
        { limit: 10 }
    );
}
```

### RPC

Its used to communicate with Odoo controller routes.

In Odoo 19:

```js
import { rpc } from "@web/core/network/rpc";

const result = await rpc("/my_module/get_data", {
    record_id: 10,
});
```

#### ORM vs RPC

| ORM | RPC |
|---|---|
| Communicate with Python model methods | Communicate with controller routes |
| Requires model name | Requires route URL |
| orm.call() | rpc() |

Note: Access rights and record rules must be checked
on the server side, not only in the OWL component.

### Registry

Its used to register items so they can be accessed by the Odoo web client.

```js
import { registry } from "@web/core/registry";
```

Common registry categories:

| Category | Purpose |
|---|---|
| actions | Client actions |
| fields | Custom field widgets |
| views | Custom views |
| services | Custom services |
| systray | Systray components |
| user_menuitems | User menu items |

Example:

```js
registry.category("actions").add(
    "module_name.counter_action",
    Counter
);
```

### Client Action

Its used to open an OWL component as a page inside Odoo.

#### Step 1: Register the component in JS

```js
registry.category("actions").add(
    "module_name.counter_action",
    Counter
);
```

#### Step 2: Create the XML action

In views/counter_views.xml:

```xml
<odoo>
    <record id="action_counter" model="ir.actions.client">
        <field name="name">Counter</field>
        <field name="tag">module_name.counter_action</field>
    </record>

    <menuitem id="menu_counter"
              name="Counter"
              action="action_counter"/>
</odoo>
```

Note: The tag in ir.actions.client must match the
key registered in JS.

### Custom Field Widget

Its used to change how a field is displayed or handled
inside an Odoo view.

#### JS

```js
import { Component } from "@odoo/owl";
import { registry } from "@web/core/registry";
import { standardFieldProps } from
    "@web/views/fields/standard_field_props";

export class CustomCharField extends Component {
    static template = "module_name.CustomCharField";

    static props = {
        ...standardFieldProps,
    };

    get value() {
        return this.props.record.data[this.props.name];
    }

    onChange(event) {
        this.props.record.update({
            [this.props.name]: event.target.value,
        });
    }
}

registry.category("fields").add("custom_char", {
    component: CustomCharField,
    supportedTypes: ["char"],
});
```

#### XML Template

```xml
<templates xml:space="preserve">
    <t t-name="module_name.CustomCharField">
        <span t-if="props.readonly" t-esc="value"/>

        <input t-else=""
               class="o_input"
               t-att-value="value || ''"
               t-on-change="onChange"/>
    </t>
</templates>
```

#### Using the Widget in a View

```xml
<field name="name" widget="custom_char"/>
```

### Patching

Its used to extend or modify existing JS components
without modifying the original source code.

Its similar to overriding methods in Python inheritance.

```js
import { patch } from "@web/core/utils/patch";
import { FormController } from
    "@web/views/form/form_controller";

patch(FormController.prototype, {
    setup() {
        super.setup(...arguments);

        console.log("Form controller patched");
    },
});
```

- Use .prototype to patch instance methods.
- Use super to execute the original method.
- A patch can affect all instances of the original component.

### Template Inheritance

Its used to extend an existing OWL XML template
using XPath.

There are two inheritance modes:
1. extension: Modify the existing template.
2. primary: Create a new template based on an existing one.

```xml
<templates xml:space="preserve">
    <t t-name="module_name.ExtendedCounter"
       t-inherit="other_module.Counter"
       t-inherit-mode="extension">

        <xpath expr="//button" position="after">
            <span>Additional Content</span>
        </xpath>

    </t>
</templates>
```

### Debugging OWL

Enable assets debug mode:

```plain
http://localhost:8069/odoo?debug=assets
```

Use the browser developer tools (F12) to check the console.

Common errors:

| Error | Possible Reason |
|---|---|
| Missing template | Wrong template name or XML not loaded |
| OwlError | Error in the component or template |
| KeyNotFoundError | Component not registered in the required registry |
| Missing dependencies | Wrong import or required assets not loaded |
| RPC_ERROR | Error occurred on the Odoo server |

After updating OWL files:
1. Upgrade the module if the manifest or action changed.
2. Refresh the browser using Ctrl + Shift + R.
3. Check the browser console.
4. Make sure the JS and XML files are loaded.

## Odoo ORM

ORM stands for Object Relational Mapping.

Its used to communicate with the database through Python
without having to write SQL queries.

### Recordset

A recordset is a collection of zero, one or multiple
records belonging to the same Odoo model.

```python
orders = self.env['sale.order'].search([])
```

### self

self represents the current recordset.

It can contain zero, one or multiple records.

```python
def action_confirm(self):
    for record in self:
        record.state = 'confirmed'
```

### id vs ids

```python
# Single record ID
self.id

# List of record IDs
self.ids
```

Use id when dealing with a single record and ids when
dealing with multiple records.

### Empty Recordset

```python
records = self.env['sale.order']
```

Checking if a recordset contains records:

```python
if records:
    print("Records found")
```

### ensure_one()

Its used to ensure that self contains exactly one record.

It raises a ValueError if self contains zero or multiple
records.

```python
def action_open_record(self):
    self.ensure_one()
    return self.id
```

### exists()

Its used to return records that actually exist.

Return Type: Recordset

```python
records = self.env['sale.order'].browse([1, 2, 3]).exists()
```

## CRUD Operations

CRUD stands for:
1. Create
2. Read
3. Update
4. Delete

### create()

Purpose: Create new records

Return Type: Recordset

Creating a single record:

```python
record = self.env['res.partner'].create({
    'name': 'Abdulla',
    'email': 'test@example.com'
})
```

Creating multiple records:

```python
records = self.env['res.partner'].create([
    {'name': 'Abdulla'},
    {'name': 'Mohamed'},
])
```

### read()

Purpose: Retrieve field values from an existing recordset

Return Type: List of dictionaries

```python
records = self.env['res.partner'].browse([1, 2])

result = records.read(['name', 'email'])
```

### write()

Purpose: Update existing records

Return Type: Boolean

```python
records.write({
    'name': 'Updated Name',
})
```

Note: write() updates all records in the recordset.

### unlink()

Purpose: Delete records

Return Type: Boolean

```python
records.unlink()
```

### browse()

Purpose: Create a recordset using known record IDs

Return Type: Recordset

Single record:

```python
record = self.env['sale.order'].browse(10)
```

Multiple records:

```python
records = self.env['sale.order'].browse([10, 20, 30])
```

Note: browse() does not verify if the records exist
when creating the recordset.

### copy()

Purpose: Duplicate an existing record

Return Type: Recordset

```python
new_record = record.copy()
```

Duplicating a record and changing specific values:

```python
new_record = record.copy({
    'name': 'New Record',
})
```

## Recordset Operations

### filtered()

Purpose: Filter an existing recordset based on a condition

Return Type: Recordset

```python
confirmed_orders = orders.filtered(
    lambda record: record.state == 'sale'
)
```

Filtering based on a field:

```python
active_records = records.filtered('active')
```

### filtered_domain()

Its similar to filtered() but uses a domain instead
of a lambda function.

Return Type: Recordset

```python
confirmed_orders = orders.filtered_domain([
    ('state', '=', 'sale')
])
```

### mapped()

Purpose: Retrieve specific field values from a recordset

Return Type: List or Recordset

Retrieving non-relational field values:

```python
names = orders.mapped('name')

# Result: List of names
```

Retrieving relational field values:

```python
partners = orders.mapped('partner_id')

# Result: Recordset of partners
```

Accessing nested field values:

```python
emails = orders.mapped('partner_id.email')
```

Using lambda:

```python
amounts = orders.mapped(
    lambda record: record.amount_total
)
```

### sorted()

Purpose: Sort an existing recordset

Return Type: Recordset

```python
sorted_orders = orders.sorted(
    key='amount_total',
    reverse=True
)
```

Using lambda:

```python
sorted_orders = orders.sorted(
    key=lambda record: record.amount_total
)
```

### grouped()

Purpose: Group an existing recordset based on a field or function

Return Type: Dictionary containing recordsets

```python
grouped_orders = orders.grouped('state')
```

Accessing a specific group:

```python
draft_orders = grouped_orders.get('draft')
```

## Recordset Set Operations

Set operations are used to combine or compare recordsets
belonging to the same model.

```python
records1 = self.env['sale.order'].browse([1, 2, 3])
records2 = self.env['sale.order'].browse([3, 4, 5])
```

### Union (|)

Combine two recordsets without duplicates.

```python
result = records1 | records2

# IDs: [1, 2, 3, 4, 5]
```

### Intersection (&)

Return records that exist in both recordsets.

```python
result = records1 & records2

# IDs: [3]
```

### Difference (-)

Return records from the first recordset that do not
exist in the second recordset.

```python
result = records1 - records2

# IDs: [1, 2]
```

### Membership (in)

Check if a single record belongs to a recordset.

```python
record = self.env['sale.order'].browse(1)

if record in records1:
    print("Record found")
```

## Python Functions with Recordsets

### len()

Return the number of records.

```python
count = len(records)
```

### sum()

Return the sum of numeric values.

```python
total = sum(orders.mapped('amount_total'))
```

### any()

Return True if at least one record meets the condition.

```python
has_confirmed = any(
    record.state == 'sale' for record in orders
)
```

### all()

Return True if all records meet the condition.
It also returns True for an empty recordset.

```python
all_confirmed = all(
    record.state == 'sale' for record in orders
)
```

## ORM Methods Comparison

| Method | Purpose | Return Type |
|---|---|---|
| create() | Create records | Recordset |
| read() | Retrieve field values | List of dictionaries |
| write() | Update records | Boolean |
| unlink() | Delete records | Boolean |
| copy() | Duplicate records | Recordset |
| browse() | Access records using IDs | Recordset |
| exists() | Return existing records | Recordset |
| search() | Find records using a domain | Recordset |
| search_count() | Count matching records | Integer |
| search_read() | Search and retrieve field values | List of dictionaries |
| search_fetch() | Search and preload field values | Recordset |
| filtered() | Filter a recordset | Recordset |
| filtered_domain() | Filter using a domain | Recordset |
| mapped() | Extract field values | List or Recordset |
| sorted() | Sort a recordset | Recordset |
| grouped() | Group a recordset | Dictionary |
| ensure_one() | Ensure a single record | Recordset |

## Common ORM Comparisons

### search() vs browse()

| search() | browse() |
|---|---|
| Uses a domain | Uses record IDs |
| Finds matching records | Accesses known IDs |
| Executes a database search | Creates a recordset |

### search() vs filtered()

| search() | filtered() |
|---|---|
| Searches the model | Filters an existing recordset |
| Uses a domain | Uses a function, field or domain |
| Suitable for retrieving records | Suitable when records are already retrieved |

### browse() vs exists()

| browse() | exists() |
|---|---|
| Creates a recordset from IDs | Filters out missing records |
| Does not verify existence immediately | Checks record existence |

### filtered() vs mapped()

| filtered() | mapped() |
|---|---|
| Selects records | Extracts values |
| Returns a recordset | Returns a list or recordset |

## Odoo Environment

The environment contains information about the current
execution of Odoo.

Its used to access models, users, companies, context
and the database cursor.

### env

Accessing the environment:

```python
self.env
```

Accessing another model:

```python
self.env['sale.order']
```

### env.user

Returns the current user as a res.users recordset.

```python
user = self.env.user

user.name
user.email
user.company_id
```

### env.uid

Returns the current user ID.

```python
user_id = self.env.uid
```

### env.company

Returns the current active company as a recordset.

```python
company = self.env.company
```

### env.companies

Returns the companies currently enabled in the environment.

```python
companies = self.env.companies
```

### env.context

Returns the context containing information related to
the current execution.

```python
context = self.env.context
```

### env.ref()

Its used to retrieve a record using its external ID.

```python
group = self.env.ref('base.group_user')
```

Avoid raising an exception if the external ID does not exist:

```python
record = self.env.ref(
    'module_name.record_id',
    raise_if_not_found=False
)
```

### env.cr

Returns the current database cursor.

Its used to execute SQL queries directly.

```python
self.env.cr.execute(
    "SELECT id FROM res_partner WHERE id = %s",
    (10,)
)

result = self.env.cr.fetchall()
```

Note: Direct SQL does not automatically apply ORM access
rights and record rules.

### Environment Summary

| Attribute / Method | Purpose | Return Type |
|---|---|---|
| env['model'] | Access a model | Recordset |
| env.user | Current user | Recordset |
| env.uid | Current user ID | Integer |
| env.company | Current company | Recordset |
| env.companies | Enabled companies | Recordset |
| env.context | Execution context | Mapping |
| env.ref() | Retrieve using external ID | Recordset |
| env.cr | Database cursor | Cursor |
| env.lang | Current language code | String |
| env.su | Superuser mode | Boolean |

## Context

Context is used to pass additional information between
methods, models, views and actions without storing it
in the database.

### Accessing Context Values

```python
value = self.env.context.get('key')
```

With a default value:

```python
value = self.env.context.get('key', False)
```

### with_context()

Its used to extend or change the context of a recordset.

```python
records = self.with_context(custom_key=True)
```

The original recordset context remains unchanged.

### Passing Multiple Context Values

```python
records = self.with_context(
    custom_key=True,
    lang='en_US',
    active_test=False,
)
```

### Passing Context Between Methods

```python
def action_confirm(self):
    self.with_context(
        from_confirmation=True
    )._process_record()

def _process_record(self):
    if self.env.context.get('from_confirmation'):
        print("Called from confirmation")
```

### Replacing Context

Passing an empty dictionary removes the existing
context values from the returned recordset.

```python
records = self.with_context({})
```

### Common Context Keys

#### active_test

By default, many Odoo models exclude archived records
from search results.

Setting active_test to False includes archived records.

```python
records = self.env['res.partner'].with_context(
    active_test=False
).search([])
```

Note: This does not bypass access rights or record rules.

#### lang

Its used to change the language used by the ORM.

```python
record = self.with_context(lang='ar_001')
```

#### tz

Its used to pass timezone information.

```python
record = self.with_context(tz='Asia/Bahrain')
```

#### default_

Its used to set default field values when creating records
if those values are not explicitly provided.

```python
record = self.env['res.partner'].with_context(
    default_name='Abdulla'
).create({})
```

Using context in XML:

```xml
<field name="partner_id"
       context="{'default_is_company': True}"/>
```

The field name must be added after default_.

#### tracking_disable

Its used to disable mail.thread features when creating
or updating records.

```python
record.with_context(
    tracking_disable=True
).write({
    'name': 'Updated Name'
})
```

#### mail_notrack

Its used to disable field change tracking.

```python
record.with_context(
    mail_notrack=True
).write({
    'name': 'Updated Name'
})
```

#### active_id

Returns the ID of the active record when provided
by an action or wizard.

```python
active_id = self.env.context.get('active_id')
```

#### active_ids

Returns the IDs of selected records.

```python
active_ids = self.env.context.get('active_ids', [])
```

#### active_model

Returns the technical name of the active model.

```python
active_model = self.env.context.get('active_model')
```

Example of accessing selected records from a wizard:

```python
model = self.env.context.get('active_model')
ids = self.env.context.get('active_ids', [])

records = self.env[model].browse(ids)
```

Note: active_id, active_ids and active_model are not
available in every context.

### Common Context Keys Summary

| Key | Purpose |
|---|---|
| active_test | Control filtering of archived records |
| lang | Change language |
| tz | Set timezone |
| default_field_name | Set a default field value |
| tracking_disable | Disable mail.thread features |
| mail_notrack | Disable field tracking |
| active_id | Active record ID |
| active_ids | Selected record IDs |
| active_model | Active model name |
| allowed_company_ids | Companies enabled in the environment |

## Environment Modification Methods

### sudo()

Its used to execute operations in superuser mode,
bypassing access rights and record rules.

```python
records = self.env['sale.order'].sudo().search([])
```

Note: sudo() does not change the current user ID.

It should only be used when required because it can
bypass company restrictions and expose restricted records.

### with_user()

Its used to execute an operation as another user
with that user's permissions.

```python
user = self.env['res.users'].browse(10)

records = self.with_user(user)
```

### with_company()

Its used to change the current company of a recordset.

```python
company = self.env['res.company'].browse(2)

records = self.with_company(company)
```

Example of retrieving a company-dependent field:

```python
cost = product.with_company(company).standard_price
```

Note: with_company() changes the active company but
does not automatically restrict all searches to that company.

### with_env()

Its used to attach a recordset to another environment.

```python
records = self.with_env(other_env)
```

### Chaining Environment Methods

Multiple environment methods can be used together.

```python
records = self.env['sale.order'].with_user(
    user
).with_company(
    company
).with_context(
    active_test=False
).search([])
```

## Environment Methods Comparison

| Method | Purpose |
|---|---|
| with_context() | Modify execution context |
| sudo() | Bypass access rights and record rules |
| with_user() | Change the execution user |
| with_company() | Change the active company |
| with_env() | Replace the environment |

Note: These methods return a recordset with a modified
environment. They do not modify the original recordset.

## Model Types

There are three main model types in Odoo.

### models.Model

Its used to create normal models where records are
stored permanently in the database.

```python
from odoo import models, fields

class Ticket(models.Model):
    _name = 'ticket.ticket'
    _description = 'Ticket'

    name = fields.Char()
```

### models.TransientModel

Its used to create temporary records that are
automatically cleaned by Odoo.

Its mainly used for wizards.

```python
class TicketWizard(models.TransientModel):
    _name = 'ticket.wizard'
    _description = 'Ticket Wizard'

    reason = fields.Text()
```

### models.AbstractModel

Its used to define reusable fields and methods
without creating a database table by default.

```python
class TicketMixin(models.AbstractModel):
    _name = 'ticket.mixin'
    _description = 'Ticket Mixin'

    reference = fields.Char()

    def get_reference(self):
        self.ensure_one()
        return self.reference
```

### Model Types Comparison

| Model Type | Database Table | Purpose |
|---|---|---|
| Model | Yes | Permanent records |
| TransientModel | Yes | Temporary records and wizards |
| AbstractModel | No by default | Reusable logic and mixins |

## Model Attributes

| Attribute | Purpose |
|---|---|
| _name | Technical name of the model |
| _description | Description of the model |
| _inherit | Inherit an existing model |
| _inherits | Delegation inheritance |
| _rec_name | Field used to identify records by name |
| _order | Default order of records |
| _table | Database table name |
| _auto | Automatically create a database table |
| _log_access | Enable automatic access log fields |

Example:

```python
class Ticket(models.Model):
    _name = 'ticket.ticket'
    _description = 'Ticket'
    _rec_name = 'reference'
    _order = 'id desc'

    reference = fields.Char()
```

### Automatic Fields

Odoo automatically provides the following fields
on regular models:

| Field | Purpose |
|---|---|
| id | Record ID |
| create_uid | User who created the record |
| create_date | Record creation date |
| write_uid | User who last updated the record |
| write_date | Last update date |
| display_name | Display name of the record |

The access log fields depend on _log_access.

## Model Inheritance

There are three types of model inheritance in Odoo.

### 1. Extension Inheritance

Its used to extend an existing model without
creating a new model.

```python
class SaleOrder(models.Model):
    _inherit = 'sale.order'

    external_reference = fields.Char()
```

The original sale.order model will contain the new field.

### 2. Classical Inheritance

Its used to create a new model based on an existing model.

The new model inherits its fields and methods.

```python
class SpecialTicket(models.Model):
    _name = 'special.ticket'
    _inherit = 'ticket.ticket'
    _description = 'Special Ticket'

    special_reference = fields.Char()
```

The original model remains separate from the new model.

### 3. Delegation Inheritance

Its used to access fields from another model through
a Many2one relationship.

```python
class CustomEmployee(models.Model):
    _name = 'custom.employee'
    _description = 'Custom Employee'

    _inherits = {
        'res.partner': 'partner_id',
    }

    partner_id = fields.Many2one(
        'res.partner',
        required=True,
        ondelete='cascade'
    )
```

Accessing inherited fields:

```python
employee.name
employee.email
```

Note: Delegation inheritance inherits fields but
does not inherit methods.

### Inheritance Comparison

| Attribute | New Model | Inherits Fields | Inherits Methods |
|---|---|---|---|
| _inherit | No | Yes | Yes |
| _name + _inherit | Yes | Yes | Yes |
| _inherits | Yes | Yes | No |

### Multiple Inheritance

Its used to inherit multiple models or mixins.

```python
class Ticket(models.Model):
    _name = 'ticket.ticket'
    _description = 'Ticket'

    _inherit = [
        'mail.thread',
        'mail.activity.mixin',
        'ticket.mixin',
    ]
```

### Overriding Existing Fields

Its possible to modify the attributes of an existing
field without redefining all its attributes.

```python
class SaleOrder(models.Model):
    _inherit = 'sale.order'

    client_order_ref = fields.Char(required=True)
```

### Extending a Selection Field

selection_add is used to add new selection values
without replacing the original values.

```python
state = fields.Selection(
    selection_add=[
        ('waiting', 'Waiting'),
    ],
    ondelete={
        'waiting': 'set default',
    }
)
```

Note: set default requires a valid default value for
the field.

## Method Overriding

Method overriding is used to modify the behavior of
an existing method.

### super()

Its used to call the next implementation of a method
in the inheritance chain.

```python
def action_confirm(self):
    result = super().action_confirm()

    # Custom business logic

    return result
```

### Before vs After super()

Business logic before super():

```python
def action_confirm(self):
    # Validation before confirmation

    return super().action_confirm()
```

Business logic after super():

```python
def action_confirm(self):
    result = super().action_confirm()

    # Execute logic after confirmation

    return result
```

| Position | Purpose |
|---|---|
| Before super() | Validation or modifying input values |
| After super() | Processing the result or performing additional operations |

## Overriding CRUD Methods

### Overriding create()

Its used to execute custom logic when creating records.

In Odoo its recommended to support the creation
of multiple records.

```python
@api.model_create_multi
def create(self, vals_list):
    for vals in vals_list:
        vals.setdefault('user_id', self.env.uid)

    records = super().create(vals_list)

    return records
```

#### vals_list

A list of dictionaries containing values that will
be used to create records.

```python
vals_list = [
    {'name': 'Ticket 1'},
    {'name': 'Ticket 2'},
]
```

Return Type: Recordset

### Overriding write()

Its used to execute custom logic when updating records.

```python
def write(self, vals):
    if vals.get('state') == 'resolved':
        vals.setdefault(
            'end_date',
            fields.Date.context_today(self)
        )

    result = super().write(vals)

    return result
```

#### vals

A dictionary containing the fields being updated.

```python
vals = {
    'state': 'resolved',
    'name': 'Updated Ticket',
}
```

Note: vals contains only the values passed to write(),
not all the fields of the record.

Return Type: Boolean

### Overriding unlink()

Its used to execute additional logic when deleting records.

```python
def unlink(self):
    # Custom logic before deleting records

    return super().unlink()
```

Return Type: Boolean

### Restricting Record Deletion

@api.ondelete is recommended for business rules
that prevent records from being deleted.

```python
from odoo.exceptions import UserError

@api.ondelete(at_uninstall=False)
def _unlink_except_draft(self):
    for record in self:
        if record.state != 'draft':
            raise UserError(
                "Only draft records can be deleted."
            )
```

at_uninstall=False means the validation will not
run during module uninstallation.

### unlink() vs @api.ondelete

| unlink() | @api.ondelete |
|---|---|
| Override the deletion operation | Add deletion validation |
| Requires calling super() | Does not require super() |
| Can interfere with module uninstallation | Can skip validation during uninstallation |

## Common Mistakes in Method Overriding

### Missing Return Statement

Incorrect:

```python
def write(self, vals):
    super().write(vals)
```

Correct:

```python
def write(self, vals):
    return super().write(vals)
```

### Calling super() Inside a Loop

Incorrect:

```python
def action_confirm(self):
    for record in self:
        super().action_confirm()
```

Correct:

```python
def action_confirm(self):
    for record in self:
        # Validate each record
        pass

    return super().action_confirm()
```

### Recursive Method Call

Incorrect:

```python
def write(self, vals):
    self.write(vals)
```

This will keep calling the same method.

Correct:

```python
def write(self, vals):
    return super().write(vals)
```

### Accessing Missing Dictionary Keys

Incorrect:

```python
if vals['state'] == 'resolved':
    pass
```

Correct:

```python
if vals.get('state') == 'resolved':
    pass
```

### CRUD Overriding Summary

| Method | Input | Return Type |
|---|---|---|
| create() | List of dictionaries | Recordset |
| write() | Dictionary | Boolean |
| unlink() | None | Boolean |

Important:
1. Always support multiple records when possible.
2. Call super() to preserve existing functionality.
3. Return the expected data type.
4. Do not assume that all fields are available in vals.
5. Avoid unnecessary calls to ensure_one().
6. Add the inherited model's module to depends in the manifest.

## API Decorators

Decorators are used to define how and when a method
should execute in Odoo.

```python
from odoo import api, models, fields
```

### @api.model

Its used for methods that work at the model level
rather than on specific records.

self is still a recordset, but the records inside
self are not relevant to the method.

```python
@api.model
def get_ticket_count(self):
    return self.search_count([])
```

Calling the method:

```python
count = self.env['ticket.ticket'].get_ticket_count()
```

Common uses:
- Model-level operations
- Retrieving configuration
- Creating helper methods
- Overriding default_get()

### @api.model_create_multi

Its used to support the creation of single or
multiple records.

```python
@api.model_create_multi
def create(self, vals_list):
    for vals in vals_list:
        vals.setdefault('user_id', self.env.uid)

    return super().create(vals_list)
```

Even when creating a single record, the decorator
converts the dictionary into a list of dictionaries.

### @api.depends

Its used to define the fields that trigger the
recomputation of a computed field.

```python
total = fields.Float(
    compute='_compute_total',
    store=True
)

@api.depends('quantity', 'price')
def _compute_total(self):
    for record in self:
        record.total = record.quantity * record.price
```

#### Relational Dependencies

Its possible to depend on fields from related models.

```python
@api.depends('order_line.price_subtotal')
def _compute_total(self):
    for record in self:
        record.total = sum(
            record.order_line.mapped('price_subtotal')
        )
```

Note: The computed method must assign a value to
the computed field for every record in self.

### @api.depends_context

Its used when a non-stored computed field depends
on specific context values.

```python
display_amount = fields.Float(
    compute='_compute_display_amount'
)

@api.depends('amount')
@api.depends_context('show_amount')
def _compute_display_amount(self):
    for record in self:
        if self.env.context.get('show_amount'):
            record.display_amount = record.amount
        else:
            record.display_amount = 0.0
```

Accessing the computed value with a different context:

```python
amount = record.with_context(
    show_amount=True
).display_amount
```

Special supported context dependencies:

| Key | Description |
|---|---|
| company | Current company |
| uid | Current user and superuser mode |
| active_test | Archived record filtering |

Note: @api.depends_context is intended for non-stored
computed fields.

### @api.onchange

Its used to update field values when another field
changes in the form view.

```python
@api.onchange('quantity', 'price')
def _onchange_total(self):
    self.total = self.quantity * self.price
```

#### Returning a Warning

```python
@api.onchange('quantity')
def _onchange_quantity(self):
    if self.quantity < 0:
        return {
            'warning': {
                'title': 'Invalid Quantity',
                'message': 'Quantity cannot be negative.',
            }
        }
```

Important:
- Does not automatically execute during create() or write().
- Works with temporary form values (pseudo-records).
- Does not support dotted dependencies.
- Do not use CRUD methods on the onchange pseudo-record.
- Use field assignments or update() instead.

### @api.constrains

Its used to validate field values when creating
or updating records.

```python
from odoo.exceptions import ValidationError

@api.constrains('amount')
def _check_amount(self):
    for record in self:
        if record.amount <= 0:
            raise ValidationError(
                "Amount must be greater than zero."
            )
```

Validating multiple fields:

```python
@api.constrains('start_date', 'end_date')
def _check_dates(self):
    for record in self:
        if record.start_date and record.end_date:
            if record.end_date < record.start_date:
                raise ValidationError(
                    "End date cannot be before start date."
                )
```

Important:
- Executed when one of the declared fields is included
  in create() or write().
- Does not support dotted relational field names.
- Raise ValidationError when the validation fails.

### @api.ondelete

Its used to execute validation before deleting records.

```python
from odoo.exceptions import UserError

@api.ondelete(at_uninstall=False)
def _unlink_except_draft(self):
    for record in self:
        if record.state != 'draft':
            raise UserError(
                "Only draft records can be deleted."
            )
```

| Value | Description |
|---|---|
| at_uninstall=False | Skip validation during module uninstallation |
| at_uninstall=True | Execute validation during module uninstallation |

Normally at_uninstall=False is recommended for
business validations.

### @api.autovacuum

Its used to execute cleanup methods through Odoo's
daily autovacuum scheduled action.

Example of deleting expired temporary logs:

```python
@api.autovacuum
def _cleanup_expired_logs(self):
    expired_logs = self.search([
        ('expiration_date', '<', fields.Date.today())
    ])

    expired_logs.unlink()
```

Common uses:
- Removing expired records
- Cleaning temporary data
- Removing old logs

Note: Autovacuum method names must start with _.

### @api.private

Its used to prevent a method from being called
remotely through RPC.

```python
@api.private
def process_internal_data(self):
    # Internal business logic
    pass
```

The method can still be called internally from Python.

Normally private methods are defined by adding _
before the method name.

```python
def _process_internal_data(self):
    pass
```

### @api.readonly

Its used to indicate that a method can execute using
a read-only database cursor when called through RPC.

```python
@api.model
@api.readonly
def get_ticket_count(self):
    return self.search_count([])
```

Note: The method should not create, update or
delete records.

## API Decorators Comparison

| Decorator | Purpose | When Executed |
|---|---|---|
| @api.model | Model-level method | When called |
| @api.model_create_multi | Batch record creation | During create() |
| @api.depends | Field dependencies | When recomputation is required |
| @api.depends_context | Context dependencies | When computing under a different context |
| @api.onchange | Update form values | When a form field changes |
| @api.constrains | Validate records | During create() or write() |
| @api.ondelete | Validate deletion | During unlink() |
| @api.autovacuum | Automatic cleanup | Daily autovacuum job |
| @api.private | Prevent remote execution | When RPC access is checked |
| @api.readonly | Support read-only RPC execution | When called through RPC |

## Common Decorator Comparisons

### @api.depends vs @api.onchange

| @api.depends | @api.onchange |
|---|---|
| Computes field values | Updates form values |
| Works through the ORM | Mainly works in form views |
| Supports relational dependencies | Supports simple field names |
| Can be stored in the database | Does not save changes directly |

### @api.constrains vs @api.onchange

| @api.constrains | @api.onchange |
|---|---|
| Enforces business validation | Provides immediate UI feedback |
| Executes during create() or write() | Executes during form changes |
| Can prevent saving invalid records | Cannot guarantee data integrity |
| Raises ValidationError | Can return warnings |

### @api.model vs @api.model_create_multi

| @api.model | @api.model_create_multi |
|---|---|
| General model-level operations | Record creation |
| Record contents are not relevant | Processes vals_list |
| Return type depends on the method | Returns newly created records |

### When No Decorator Is Required

Normal record-level methods do not require a decorator.

```python
def action_confirm(self):
    for record in self:
        record.state = 'confirmed'
```

The same applies when overriding write() or unlink().

```python
def write(self, vals):
    return super().write(vals)

def unlink(self):
    return super().unlink()
```