Since odoo 9 `project_timesheet` is renamed in odoo 10 to `sale_timesheets` | Модуль переименован в 10 Оде

    models.Model - модуль имеет постоянное представление в каталоге Оды (и в БД)
    models.Transient - модуль имеет представление в БД, но хранится пока работает мастер
    models.Abstract - не хранится в БД, используется для наследования

Пример

    class TTask(models.Model):