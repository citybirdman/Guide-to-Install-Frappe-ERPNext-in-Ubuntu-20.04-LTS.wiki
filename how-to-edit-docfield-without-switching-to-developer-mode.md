# First to you bench directory then run this command to get to you site console:
`bench --site sitename console`

# Second you get your field with this command

`docfield = frappe.get_meta("Your Doctype").get_field("Your Fieldname")`

# Third change the field type

`docfield.fieldtype = new_fieldtype`

# at last commit your changes

`frappe.db.commit()`
`frappe.clear_cache()`