As much as I'd like to write code that's bug-free, the reality is sometimes those little critters slip through the cracks. But fear not, dear readers and fellow code connoisseurs! Welcome to the "Erratas" Section, where we embark on a delightful quest to hunt down and squash those pesky bugs that have found their way into our codebase.

While our aim is always perfection, we embrace the inevitability of imperfection in the coding universe. So, grab your virtual bug swatter and join us on this whimsical journey to polish our code and ensure a smoother reading and coding experience for all.


# Chapter 7

## Bug in the `arraysDiff()` function.

As noted by @terrence-ou , the current implementation of the `arraysDiff()` function doesn't deal with duplicate values.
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


### Solution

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

