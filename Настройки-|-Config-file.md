v7 : `log_handler = [':INFO', ...]`  Как список на Питоне (as a python list)

v8 (git version) should be:

`log_handler = :ALL,:DEBUG,openerp.orm:DEBUG,werkzeug:DEBUG`

Запятые без скобок (just separated with comma, no brackets!) 

[Справка](http://www.vionblog.com/openerp-server-conf-for-openerp-7-explained/) по файлу настроек для 7 оды, некоторые ещё применимы
