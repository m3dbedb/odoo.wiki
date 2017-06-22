Since odoo 8 tags

` <openerp>`

`   <data>`

are replaced with

` <odoo>`

Примеры:

Наследование тега kanban, добавление атрибута:
`<xpath expr="//kanban[contains(<ls user="class" />, 'oe_background_grey o_kanban_dashboard o_project_kanban')]" position="attributes">`
    `<attribute name="default_group_by">stage_id</attribute>`
`</xpath>`

Добавление заголовка:
`<xpath expr="/form/*" position="before">`
   `<header>`
       `<field name="stage_id" widget="statusbar" clickable="True" options="{'fold_field': 'fold'}"/>`
   `</header>`
`</xpath>`