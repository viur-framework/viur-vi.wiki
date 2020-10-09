# Tree / Hierarchy / File / Browser Handler

There are different ways to display a hierarchy or a tree.

The display is controlled by the handler in the adminInfo. The following values are valid.

- tree: default tree widget
- tree.file (tree.simple.file): a step by step navigation through the tree with file leafs
- tree.browser: step-by-step navigation through the tree
- hierarchy: like default tree widget but without leafs


# Porting
* html5.ext.popup > flare.popup
* html5.ignite.Input > flare.input import Input
* html5.ignite.Table > flare.ignite import Table
* vi.network > flare.network
* html5.utils > flare.utils
* YesNoDialog > flare.popup import Confirm
* InputDialog > flare.popup import Prompt

***
# Flare Next
## Icon Class
**BREAKING:** removed embedsvg and icon parameter
> Porting: rename _embedsvg_ and _icon_ to _name_

**NEW:** added path parameter
> The Icon class can now has a path to an icon instead of a icon name 




