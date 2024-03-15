As much as I'd like to write code that's bug-free, the reality is sometimes those little critters slip through the cracks. But fear not, dear readers and fellow code connoisseurs! Welcome to the "Erratas" Section, where we embark on a delightful quest to hunt down and squash those pesky bugs that have found their way into our codebase.

While our aim is always perfection, we embrace the inevitability of imperfection in the coding universe. So, grab your virtual bug swatter and join us on this whimsical journey to polish our code and ensure a smoother reading and coding experience for all.


# Chapter 8

## Bug in the `createFragmentNode()` function

Credit goes to @sabatavdgiridze for realizing about this, and providing a great explanation of where the problem was.
The fix in the code was made in this [Pull Request ](https://github.com/angelsolaorbaiceta/fe-fwk-book/pull/238).

The `createFragmentNode()` function was implemented like follows in listing 8.5:

```javascript
function createFragmentNodes(vdom, parentEl, index, hostComponent) {
  const { children } = vdom
  vdom.el = parentEl

  children.forEach((child, i) =>
    mountDOM(child, parentEl, index ? index + i : null, hostComponent)
  )
}
```

But the logic incrementing the `index` variable (`index ? index + i : null`) has two issues:

1. When `index = 0` the condition `index ? index + 1 : null` evaluates `0` in a boolean context and yields `false` (JS, wtf??). Thus, instead of prepending the element, it was appended at the end (a `null` value for `index` means appending).
2. There are two cases where incrementing the `index` by one fails:
    - When the node is of `type == 'component'`: in this case, the component's view might have more than one top-level nodes. This happens when the component returns a fragment. The `index` variable needs to be incremented according to the number of items in that fragment.
    - When the node is of `type == 'fragment'`: in this case, the `index` variable also needs to be incremented according to the number of items in that fragment.

### The Fix

Fixing this issue is as simple as changing the logic that increments the `index` variable to account for the cases of components with fragments:

```javascript
function createFragmentNodes(vdom, parentEl, index, hostComponent) {
  const { children } = vdom
  vdom.el = parentEl

  for (const child of children) {
    mountDOM(child, parentEl, index, hostComponent)

    if (index == null) {
      continue
    }

    switch (child.type) {
      case DOM_TYPES.FRAGMENT:
        index += child.children.length
        break
      default:
        index++
    }
  }
}
```

Then, in **chapter 11**, after listing 11.5, you want to add a `switch` `case` to account for components:

```diff
function createFragmentNodes(vdom, parentEl, index, hostComponent) {
  const { children } = vdom
  vdom.el = parentEl

  for (const child of children) {
    mountDOM(child, parentEl, index, hostComponent)

    if (index == null) {
      continue
    }

    switch (child.type) {
      case DOM_TYPES.FRAGMENT:
        index += child.children.length
        break
++    case DOM_TYPES.COMPONENT:
++      index += child.component.elements.length
++      break
      default:
        index++
    }
  }
}
```

