Since odoo 9 openerp keyword is replaced with odoo:

was
`from openerp import api, fields, models, _`
`from openerp.exceptions import ValidationError`

now
`from odoo import api, fields, models, _`
`from odoo.exceptions import ValidationError`