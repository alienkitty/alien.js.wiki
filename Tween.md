Promises, milliseconds, common names for easing functions and simplified syntax.

This ES module requires the peer dependency [gsap](https://github.com/greensock/GSAP).

### Usage

```js
import { tween } from './Tween.js';

const data = {
    radius: 0
};

tween(data, { radius: 24, spring: 1.2, damping: 0.4 }, 1000, 'easeOutElastic');
```

### Converting from GSAP 3

Single line:

```js
import gsap from 'gsap';

// ...
gsap.to(headline, { opacity: 1, duration: 1, ease: 'none', delay: 0.3 });
```

```js
import { tween } from './Tween.js';

// ...
tween(headline, { opacity: 1 }, 1000, 'linear', 300);
```

With complete callback:

```js
import gsap from 'gsap';

// ...
gsap.to(headline, {
    opacity: 1,
    duration: 1,
    ease: 'none',
    delay: 0.3,
    onComplete: () => {
        // ...
    }
});
```

```js
import { tween } from './Tween.js';

// ...
tween(headline, { opacity: 1 }, 1000, 'linear', 300, () => {
    // ...
});
```

With update callback:

```js
import gsap from 'gsap';

// ...
gsap.to(headline, {
    opacity: 1,
    duration: 1,
    ease: 'none',
    delay: 0.3,
    onUpdate: () => {
        // ...
    }
});
```

```js
import { tween } from './Tween.js';

// ...
tween(headline, { opacity: 1 }, 1000, 'linear', 300, null, () => {
    // ...
});
```

With complete and update callbacks:

```js
import gsap from 'gsap';

// ...
gsap.to(headline, {
    opacity: 1,
    duration: 1,
    ease: 'none',
    delay: 0.3,
    onComplete: () => {
        // ...
    },
    onUpdate: () => {
        // ...
    }
});
```

```js
import { tween } from './Tween.js';

// ...
tween(headline, { opacity: 1 }, 1000, 'linear', 300, () => {
    // complete
}, () => {
    // update
});
```

With start callback (use `delayedCall` instead for the delay):

```js
import gsap from 'gsap';

// ...
gsap.to(headline, {
    opacity: 1,
    duration: 1,
    ease: 'none',
    delay: 0.3,
    onStart: () => {
        // ...
    }
});
```

```js
import { delayedCall, tween } from './Tween.js';

// ...
delayedCall(300, () => {
    tween(headline, { opacity: 1 }, 1000, 'linear');
    // start
});
```

### Exports

### getEase

Converts a common name for an easing function to the corresponding GSAP format.

See the [Eases](https://greensock.com/docs/v3/Eases) documentation for parameter options.

See the [Easing Functions Cheat Sheet](https://easings.net/) for examples by name.

```js
import { getEase } from './Tween.js';

console.log(getEase('easeOutCubic')); // power2.out
console.log(getEase('easeOutElastic', { spring: 1, damping: 0.3 })); // elastic.out(1, 0.3)
console.log(getEase('easeOutBack', { amount: 1.7 })); // back.out(1.7)
```

### parseEase

Returns the easing function for the specified common name.

See the [gsap.parseEase()](https://greensock.com/docs/v3/GSAP/gsap.parseEase()) documentation for usage examples.

```js
import { parseEase } from './Tween.js';

fn = parseEase('easeOutQuad');
```

### delayedCall

Defers a function by the specified time.

```js
import { delayedCall } from './Tween.js';

// ...
delayedCall(500, animateIn);
// or
delayedCall(500, animateIn, delay);
// or
delayedCall(500, () => animateIn(delay));
// or
timeout = delayedCall(500, () => animateIn(delay));
```

### wait

Defers by the specified time.

```js
import { wait } from './Tween.js';

// ...
await wait(250);
```

### defer

Defers to the next tick.

```js
import { defer } from './Tween.js';

// ...
defer(resize);
// or
defer(() => resize());
// or
await defer();
```

### set

Immediately sets properties of the specified object.

See the [gsap.set()](https://greensock.com/docs/v3/GSAP/gsap.set()) documentation for parameter options.

```js
import { set } from './Tween.js';

// ...
set(element, { opacity: 0 });
```

### quickSetter

Returns a setter for the specified object.

See the [gsap.quickSetter()](https://greensock.com/docs/v3/GSAP/gsap.quickSetter()) documentation for parameter options.

```js
import { quickSetter } from './Tween.js';

// ...
setter = quickSetter(element, 'x', 'px');
setter(20);
```

### getProperty

Returns a getter or the specified property as a number.

See the [gsap.getProperty()](https://greensock.com/docs/v3/GSAP/gsap.getProperty()) documentation for parameter options.

```js
import { getProperty } from './Tween.js';

// ...
getter = getProperty(element);
console.log(getter('x')); // 20
// or
console.log(getProperty(element, 'x')); // 20
// or
console.log(getProperty(element, 'x', 'px')); // 20px
```

### tween

Tween that animates to the specified destination properties.

```js
tween( target : Object, props : Object, duration : Number, ease : Ease, delay : Number, onComplete : Function, onUpdate : Function ) : Promise
// delay is optional
tween( target : Object, props : Object, duration : Number, ease : Ease, onComplete : Function, onUpdate : Function ) : Promise
```

See the [gsap.to()](https://greensock.com/docs/v3/GSAP/gsap.to()) documentation for parameter options.

See the [Easing Functions Cheat Sheet](https://easings.net/) for examples by name.

```js
import { tween } from './Tween.js';

// ...
tween(data, { value: 0.3 }, 1000, 'linear');
```

```js
import { tween } from './Tween.js';

// ...
tween(eyelid1, { scaleY: 1.5 }, 120, 'easeOutCubic', () => {
    tween(eyelid1, { scaleY: 0.01 }, 180, 'easeOutCubic');
});
```

```js
import { tween } from './Tween.js';

// ...
await tween(eyelid1, { scaleY: 1.5 }, 120, 'easeOutCubic');
await tween(eyelid1, { scaleY: 0.01 }, 180, 'easeOutCubic');
```

```js
import { set, tween } from './Tween.js';

// ...
letters.forEach((letter, i) => {
    tween(letter, { y: -5, opacity: 0 }, 125, 'easeOutCubic', 15 * i, () => {
        set(letter, { y: 5 });
        tween(letter, { y: 0, opacity: 1 }, 300, 'easeOutCubic');
    });
});
```

```js
import { set, tween } from './Tween.js';

// ...
letters.forEach(async (letter, i) => {
    await tween(letter, { y: -5, opacity: 0 }, 125, 'easeOutCubic', 15 * i);
    set(letter, { y: 5 });
    await tween(letter, { y: 0, opacity: 1 }, 300, 'easeOutCubic');
});
```

```js
import { tween } from './Tween.js';

// ...
tween(shader.uniforms.uAlpha, { value: 1 }, 1000, 'easeOutCubic');
```

```js
import { tween } from './Tween.js';

const data = {
    start: 0,
    length: 0
};

tween(data, { length: 1 }, 1000, 'easeOutCubic', () => {
    tween(data, { start: 1 }, 1000, 'easeInOutCubic', () => {
        data.start = 0;
    }, () => {
        data.length = 1 - data.start;
    });
});
```

```js
import { tween } from './Tween.js';

// ...
tween(this, { progress: e.percent }, 2000, 'easeInOutSine', null, () => {
    if (this.progress === 1) {
        // ...
    }
});
```

### clearTween

Immediately clears all delayedCalls and tweens of the specified object.

See the [gsap.killTweensOf()](https://greensock.com/docs/v3/GSAP/gsap.killTweensOf()) documentation for parameter options.

```js
import { clearTween, delayedCall } from './Tween.js';

// ...
delayedCall(500, animateIn);
clearTween(animateIn);
```

```js
import { clearTween, delayedCall } from './Tween.js';

// ...
clearTween(timeout);
timeout = delayedCall(500, () => animateIn());
```

```js
import { clearTween, tween } from './Tween.js';

// ...
tween(data, { value: 0.3 }, 1000, 'linear');
clearTween(data);
```

### ticker

Global requestAnimationFrame event loop.

See the [gsap.ticker](https://greensock.com/docs/v3/GSAP/gsap.ticker) documentation for usage examples.

```js
import { ticker } from './Tween.js';

ticker.add(loop);

function loop(time, delta, frame) {
    // ...
}
```

### updateRoot

Manually update the global timeline.

See the [gsap.updateRoot()](https://greensock.com/docs/v3/GSAP/gsap.updateRoot()) documentation for usage examples.

```js
import gsap from 'gsap';
import { updateRoot } from './Tween.js';

// Unhooks the GSAP ticker
gsap.ticker.remove(gsap.updateRoot);

// ...
function loop(time, delta, frame) {
    updateRoot(time);
}
```

### See also

* [GSAP Eases](https://greensock.com/docs/v3/Eases)
* [gsap.parseEase()](https://greensock.com/docs/v3/GSAP/gsap.parseEase())
* [gsap.set()](https://greensock.com/docs/v3/GSAP/gsap.set())
* [gsap.quickSetter()](https://greensock.com/docs/v3/GSAP/gsap.quickSetter())
* [gsap.getProperty()](https://greensock.com/docs/v3/GSAP/gsap.getProperty())
* [gsap.to()](https://greensock.com/docs/v3/GSAP/gsap.to())
* [gsap.killTweensOf()](https://greensock.com/docs/v3/GSAP/gsap.killTweensOf())
* [gsap.ticker](https://greensock.com/docs/v3/GSAP/gsap.ticker)
* [gsap.updateRoot()](https://greensock.com/docs/v3/GSAP/gsap.updateRoot())
* [Easing Functions Cheat Sheet](https://easings.net/)
