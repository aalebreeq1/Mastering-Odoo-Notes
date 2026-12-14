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
./odoo/bin scaffold <module_name> <destination_path>
# if its not working
python odoo/bin scaffold <module_name> <destination_path>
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
three layers of security in Odoo

### 1-  Groups
its done in .xml file 

```xml
```
### 2- Access Right
its done in ir.model.access.csv
```csv
id,name,model_id:id,group_id:id, perm_read, perm_write, perm_create,perm_unlink 
access_am_my_app,produt.template,my_app_base_group, 1,1,1,1
```
### 3- record rule
its done in .xml file 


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