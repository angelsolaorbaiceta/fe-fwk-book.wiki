As much as I'd like to write code that's bug-free, the reality is sometimes those little critters slip through the cracks. But fear not, dear readers and fellow code connoisseurs! Welcome to the "Erratas" Section, where we embark on a delightful quest to hunt down and squash those pesky bugs that have found their way into our codebase.

While our aim is always perfection, we embrace the inevitability of imperfection in the coding universe. So, grab your virtual bug swatter and join us on this whimsical journey to polish our code and ensure a smoother reading and coding experience for all.


# Chapter 7

## Bug in the `arraysDiff()` function.

As noted by @terrence-ou, the current implementation of the `arraysDiff()` function doesn't deal with duplicate values.
For example:

```js
const oldArray = []
const newArray = [1, 1]

arraysDiff(oldArray, newArray)
```

Would incorrectly return:

```js
{
  added: [1],
  removed: [],
}
```

When the correct solution would have been that two `1`s were added:

```js
{
  added: [1, 1],
  removed: [],
}
```

This error didn't surface earlier because, the only use of the `arraysDiff()` function is to find the CSS classes that were added/removed from an element.
The browser deduplicates the CSS classes added to an element, and thus, this error has no visible effect in the inner working of the framework.
It's nevertheless a very interesting problem.


### The Problem

The problem is in how the added and removed items are searched for:

- added: `newArray.filter((newItem) => !oldArray.includes(newItem))`
- removed: `oldArray.filter((oldItem) => !newArray.includes(oldItem))`

That `includes()` usage stops at the first match, thus missing duplicates.


### Solution

Solving this problem requires to count how many times a given item appears in each array.
A count map is created for each array for this purpose:

```js
export function arraysDiff(oldArray, newArray) {
  const oldsCount = makeCountMap(oldArray)
  const newsCount = makeCountMap(newArray)

   ...
}
```

The `makeCountMap()` function is straightforward to implement:

```js
export function makeCountMap(array) {
  const map = new Map()

  for (const item of array) {
    map.set(item, (map.get(item) || 0) + 1)
  }

  return map
}
```

Then, we diff the keys of both maps:

```js
const diff = mapsDiff(oldsCount, newsCount)
```

> [!NOTE] 
> Note that we need to use maps and not objects, because objects don't allow types other than `string` and `Symbol` to be the keys.
> Maps don't impose a type to be used as keys.

The `mapsDiff()` function implementation is equivalent to the `objectsDiff()` one, but this time, the keys can be anything and not just `string`s or `Symbol`s:

```js
export function mapsDiff(oldMap, newMap) {
  const oldKeys = Array.from(oldMap.keys())
  const newKeys = Array.from(newMap.keys())

  return {
    added: newKeys.filter((key) => !oldMap.has(key)),
    removed: oldKeys.filter((key) => !newMap.has(key)),
    updated: newKeys.filter(
      (key) => oldMap.has(key) && oldMap.get(key) !== newMap.get(key)
    ),
  }
}
```

Then, in the `arraysDiff()` function, we have not only to see what items were added or removed, but count how many times they were added or removed:

```js
export function arraysDiff(oldArray, newArray) {
  const oldsCount = makeCountMap(oldArray)
  const newsCount = makeCountMap(newArray)
  const diff = mapsDiff(oldsCount, newsCount)

  // Added items repeated as many times as they appear in the new array
  const added = diff.added.flatMap((key) =>
    Array(newsCount.get(key)).fill(key)
  )

  // Removed items repeated as many times as they appeared in the old array
  const removed = diff.removed.flatMap((key) =>
    Array(oldsCount.get(key)).fill(key)
  )

  ...
}
```

And lastly, for the keys that were updated (items that appear in both arrays, but in a different number) we want to calculate the difference between how many times it appears in the new versus the old array.
Based on the result, we include it as addition or removal:

```js
  // Updated items have to check the difference in counts
  for (const key of diff.updated) {
    const oldCount = oldsCount.get(key)
    const newCount = newsCount.get(key)
    const diff = newCount - oldCount

    if (diff > 0) {
      added.push(...Array(diff).fill(key))
    } else {
      removed.push(...Array(-diff).fill(key))
    }
  }
```

And hence the complete implementation is:

```js
export function arraysDiff(oldArray, newArray) {
  const oldsCount = makeCountMap(oldArray)
  const newsCount = makeCountMap(newArray)
  const diff = mapsDiff(oldsCount, newsCount)

  // Added items repeated as many times as they appear in the new array
  const added = diff.added.flatMap((key) =>
    Array(newsCount.get(key)).fill(key)
  )

  // Removed items repeated as many times as they appeared in the old array
  const removed = diff.removed.flatMap((key) =>
    Array(oldsCount.get(key)).fill(key)
  )

  // Updated items have to check the difference in counts
  for (const key of diff.updated) {
    const oldCount = oldsCount.get(key)
    const newCount = newsCount.get(key)
    const delta = newCount - oldCount

    if (delta > 0) {
      added.push(...Array(delta).fill(key))
    } else {
      removed.push(...Array(-delta).fill(key))
    }
  }

  return {
    added,
    removed,
  }
}
```

Thanks @terrence-ou for reporting this error! 🤝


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

### Solution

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


# Chapter 9


## Swapping two components that have top-level fragments

See [Issue #267](https://github.com/angelsolaorbaiceta/fe-fwk-book/issues/267).

### The Problem

As explained in issue #267 there is a bug in the `patchChildren()` function that causes only the first element of a component that uses a top-level fragment to be moved.

For example, if we have the component:

```js
const Component = defineComponent({
  render() {
    return hFragment([
      h('span', {}, ['A']), 
      h('span', {}, ['B'])
    ])
  },
})
```

Which has a top-level fragment containing two spans:

```html
<span>A</span>
<span>B</span>
```

Let's mount an application using two of those components, the first with `key = a` and the second with `key = b`:

```js
const oldVdom = hFragment([
  h(Component, { key: 'a' }),
  h(Component, { key: 'b' }),
])

mountDOM(oldVdom, document.body)
```

If we now create a new vdom tree which swaps the order of the components, and patch the DOM, like so:

```javascript
const newVdom = hFragment([
  h(Component, { key: 'b' }),
  h(Component, { key: 'a' }),
])

patchDOM(oldVDom, newVDom, document.body)
```

✅ We would expect the following output:

```html
<!-- Component "key = b" -->
<span>A</span>
<span>B</span>

<!-- Component "key = a" -->
<span>A</span>
<span>B</span>
```

❌ But instead, what we get (before this fix) is:

```html
<span>A</span>
<span>A</span>

<span>B</span>
<span>B</span>
```

The problem is in the `patchChildren()` function, as only one element is moved in every case:

```js
function patchChildren(oldVdom, newVdom, hostComponent) {
  // -- snip -- //

  for (const operation of diffSeq) {
    // -- snip -- //

    switch (operation.op) {
      // -- snip -- //
      case ARRAY_DIFF_OP.MOVE: {
        const oldChild = oldChildren[originalIndex]
        const newChild = newChildren[index]
        const el = oldChild.el 👈
        const elAtTargetIndex = parentEl.childNodes[index + offset]

        parentEl.insertBefore(el, elAtTargetIndex) 👈
        patchDOM(oldChild, newChild, parentEl, hostComponent)

        break
      }
    }
  }
}
```

This works in most cases, but when the vdom to be moved is a component whose top-level element is a fragment, this code only moves the first element in the fragment.


### Solution

The solution requires the `patchChildren()` function to determine if it's attempting to move a component.
A function to check whether the vdom is a component is added in the _h.js_ file:

```js
export function isComponent({ tag }) {
  return typeof tag === 'function'
}
```

Using this function, we can determine if the move operation is attempting to move a component.
If so, we have to move all its elements (one in case the top-level is an HTML element; multiple if the top-level is a fragment):

```js
case ARRAY_DIFF_OP.MOVE: {
  const oldChild = oldChildren[originalIndex]
  const newChild = newChildren[index]
  const elAtTargetIndex = parentEl.childNodes[index + offset]

  const elementsToMove = isComponent(oldChild)
    ? oldChild.component.elements
    : [oldChild.el]
 
  // -- snip -- //

  break
}
```

> [!NOTE]
> Recall that the `Component` class' `elements` property is an array of all the top-level elements of the component.

Now, we simply need to move each element in the `elementsToMove` array:

```js
elementsToMove.forEach((el) => {
  parentEl.insertBefore(el, elAtTargetIndex)
  patchDOM(oldChild, newChild, parentEl, hostComponent)
})
```

The full code for the move case is then:

```js
case ARRAY_DIFF_OP.MOVE: {
  const oldChild = oldChildren[originalIndex]
  const newChild = newChildren[index]
  const elAtTargetIndex = parentEl.childNodes[index + offset]

  const elementsToMove = isComponent(oldChild)
    ? oldChild.component.elements
    : [oldChild.el]

  elementsToMove.forEach((el) => {
    parentEl.insertBefore(el, elAtTargetIndex)
    patchDOM(oldChild, newChild, parentEl, hostComponent)
  })

  break
}
```

> [!NOTE]
> This code should have been written as part of modifying the `patchDOM()` function in chapter 9, but I completely missed that case.
> Thanks to @Raven-79 for reporting it.
