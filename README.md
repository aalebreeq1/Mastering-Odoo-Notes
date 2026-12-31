# Mastering Odoo Development Course Note 

## odoo Roaadmap

### Python
### Odoo Framework
### ORM Methods and Decorators

## creating module using CLI
scaffold is used to create new module tempalte
it create:
```plain
__manifest__.py
__init__.py
models/__init__.py, models.py
views/templates.xml, views.xml
security/ ir.model.access.csv
controllers/ __init__.py
demo/
```
command:
```shell
python <odoo bin path> scaffold <module_name> <destination_path>
```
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

### first the file structure
```
-- module
    --static
        --src
            --components
                --each component
```

### then add them to the mainifest

``` python 
'assets' :{
    'web.assets_backend' :[
        'module_name/static/src/componentes/*/*.js',
        'module_name/static/src/componentes/*/*.xml',
        'module_name/static/src/componentes/*/*.scss'
    ]
}
```

### in JS you must import registry
```js
import {registry} from '@web/core/registry'
```

### important imports to run the code 

```js
const {Component, useState} =owl; 
```

### defining class
``` js
export class ClassName extends Component {
    setup(){
        this.state = useState({value:1})
    }
}

registry.category('actions').add('moduel_name.action_testing_js', ClassName)
```


