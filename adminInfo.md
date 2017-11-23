# adminInfo

This section of the wiki provides nearly a definitive guide to all adminInfo tweaks supported by the Vi.

## Basics

In general, the _adminInfo_ is a member variable defined in the final modules of a ViUR application. This variable targets in most cases to a dict defining several, extending configuration settings which are processed by the administration tool.

As an example, we refer to the _Person_ module as it is explained in the [official documentation](https://docs.viur.is/latest/basics.html#prototypes-and-modules).

modules/person.py:
```python
#-*- coding: utf-8 -*-
from server.prototypes import List

class Person(List):
	adminInfo = {
		"handler": "list",
		"name": u"People",
		"icon": "icons/modules/users.svg"
	}

```

Here you can see three option keys: handler, name and icon. 

### handler

**handler** is the only mandatory option. It specifies which handler the vi should use to display the module with. This can be either one of the four default handlers "list", "singleton, "hierarchy" and "tree":

- ![list](https://docs.viur.is/latest/_images/list.svg) [List](https://docs.viur.is/latest/reference_prototypes.html#server.prototypes.list.List) is the most commonly used prototype. It implements a flat collection of datasets of the same kind, which can be granulated using filters to particular selections. This prototype is used in most cases, and can be seen like a database table in a relational database management system.
- ![singleton](https://docs.viur.is/latest/_images/singleton.svg) [Singleton](https://docs.viur.is/latest/reference_prototypes.html#server.prototypes.singleton.Singleton) is a prototype for implementing modules that hold only one single dataset entry. It can be used for modules that implement application-global settings or a per-user configuration.
- ![hierarchy](https://docs.viur.is/latest/_images/hierarchy.svg) [Hierarchy](https://docs.viur.is/latest/reference_prototypes.html#server.prototypes.hierarchy.Hierarchy) is a prototype for a module that stores its data in a hierarchical structure, where every dataset can be a child of another dataset or can have its own children.
- ![tree](https://docs.viur.is/latest/_images/tree.svg) [Tree](https://docs.viur.is/latest/reference_prototypes.html#server.prototypes.tree.Tree) is used for implementing modules that store their data in a hierarchy, but differ between nodes and children. The most common usage is the File module, where nodes (Folders) and leafs (Files) are distinguished.