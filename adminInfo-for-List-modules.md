This section of the adminInfo describes only adminInfo options relating to the list handler. The list handler is the richest of all handlers in relation to customizability. A full-grown adminInfo for a list module can look like this:

```python
columns = ["creator", "order_no", "organization", "creationdate", "finishdate", "positions",
	            "stat_duration", "stat_totaltime", "stat_timediff", "stat_task_total", "stat_task_complete"]
adminInfo = {
	"name": "Order",
	"handler": "list.order",
	"icon": "/static/images/order.svg",
	"columns": columns,
	"filter": {"orderby": "finishdate", "orderdir": "1"},
	"preview": "/{{module}}/view/{{key}}",
	"actions": ["exportcsv"],
	"sortIndex": -40,
	"views": [{
		"name": u"Open",
		"icon": "icons/modules/recently-edited.svg",
		"columns": columns,
		"filter": {"state": "open", "orderby": "finishdate"}
	},
	{
		"name": u"Finished",
		"icon": "icons/modules/billing.svg",
		"columns": columns,
		"filter": {"state": "finished", "orderby": "finishdate"}
	},
	{
		"name": u"Archived",
		"icon": "icons/modules/archived.svg",
		"columns": columns,
		"filter": {"state": "archived", "orderby": "finishdate", "orderdir": "1"}
	}]
}
```

# columns

By default, a list module shows all available, visible bones in the order as they are defined in the underlying skeleton. This behavior can be entirely changed to a pre-defined selection and order using the **columns** flag, which contains a list of bone names.

```python
adminInfo = {
	"column": ["creationdate", "age", "name"]
}
```

# filter

# context

# views

# rootNodeOf