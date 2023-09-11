# Slots—Inserting external content (WIP 📝)

> [!NOTE]
> You can check the code written for this chapter in the #153 pull request.
> To checkout the code at the version in this chapter checkout the tag `ch15`.

_h.js_

```diff
  export const DOM_TYPES = {
    TEXT: 'text',
    ELEMENT: 'element',
    FRAGMENT: 'fragment',
    COMPONENT: 'component',
++  SLOT: 'slot',
  }
```

_h.js_

```js
export function hSlot(children = []) {
  return { type: DOM_TYPES.SLOT, children }
}
```
