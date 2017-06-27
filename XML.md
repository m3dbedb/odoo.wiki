Пример файла XML

    <odoo>
        <record model="{имя модели}" id="{идентификатор записи}">
            <field name="{имя поля}">{значение}</field>
        </record>
    </odoo>

Since odoo 8 tags `<openerp>` | теги заменены
`<data>`

are replaced with
`<odoo>`

Каждый тег `<record>` создаёт или меняет запись в БД

**Примеры**:

_Наследование тега `<kanban>`, добавление атрибута_:

     <xpath expr="//kanban[contains(<ls user="class" />, 'oe_background_grey o_kanban_dashboard o_project_kanban')]" position="attributes">
         <attribute name="default_group_by">stage_id</attribute>
     </xpath>

_Добавление заголовка_:

     <xpath expr="/form/*" position="before">
        <header>
            <field name="stage_id" widget="statusbar" clickable="True" options="{'fold_field': 'fold'}"/>
        </header>
     </xpath>

### Сортировка
Атрибут `group_by_full` в Odoo 10 заменён атрибутом `group_expand`

Тут будет пример использования (пока не нашёл):

    <kanban class="oe_background_grey o_kanban_dashboard o_project_kanban" > ...