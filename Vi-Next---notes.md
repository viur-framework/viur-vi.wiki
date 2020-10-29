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
> Porting: rename _embedsvg_ and _icon_ to _value_

**NEW:** added fallbackIcon parameter
> If the icon cannot be loaded, the fallback icon is used. It must be a SVG

**NEW:** added title parameter
> Will be written to the element

**NEW:** added classes parameter
> Must be a list of classes to be used additionally

## Noci Class
**BREAKING:** Has been removed
> Porting: for icons with svg, jpg or fileBone use the new icon class If you need badges, use the new BadgeIcon class provided by Icon

## SvgIcon Class
**NEW:** For a raw svg use the class SVIcon, the value could be a svgname or a svgpath.



