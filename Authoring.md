# Authoring

## Forms
In order for a component to receive keyboard input, you need to disable the keyboard controls. There is also a strange bug in iOS Safari where input components need to be manually focused.


```tsx
import {useCallback, useContext, useState} from "react";
import {Player, Utils} from "ractive-player";
const {onClick} = Utils.mobile;

function Form() {
  const player = useContext(Player.Context);
  const [value, setValue] = useState("Alice");
  const handler = useCallback((e: React.ChangeEvent<HTMLInputElement>) => setValue(e.target.value), []);

  return (
    <form>
      <input
        {...onClick((e: React.SyntheticEvent<HTMLInputElement>) => e.currentTarget.focus())}
        onBlur={player.resumeKeyCapture} onFocus={player.suspendKeyCapture}
        onChange={handler} value={value}/>
    </form>
  );
}
```

## Mobile

### Fat fingers

Controls need a larger clickable area on mobile. You can use the following to increase the clickable area of an HTML component:

```CSS
.fat-fingers {
  position: relative;
}
    
.fat-fingers::after {
  content: "";
  position: absolute;
  top: -10px;
  bottom: -10px;
  left: -10px;
  right: -10px;
}
```

We learned this trick from https://front-back.com/expand-clickable-areas-for-a-better-touch-experience/.

For SVG components, such as a `<circle/>`, you can use a duplicate element which is a bit larger and has `fill: transparent`.

### Click events

Click events do not work reliably on mobile devices; one should use touch events instead. We provide an [onClick](https://github.com/ysulyma/ractive-player/blob/master/src/utils/mobile.ts#L9) helper for this.

### Scroll events

*(coming in v2.0)* On mobile, `Player` intercepts `touchmove` events to prevent scrolling of the window. This can cause problems with scrolling in elements with `overflow: auto` and variants. To ensure an element can be scrolled, write
```typescript
<div onTouchMove={Player.allowScroll}>
```