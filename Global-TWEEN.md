# Global TWEEN

```javascript
import TWEEN, { Tween, Easing, Interpolation, autoPlay, emit, on, off } from 'es6-tween';

autoPlay(true); // TWEEN auto-runs the loop-frames

// global update event
on('update', () => {
console.log('The TWEEN constructor was updating now...');
});

// Interpolation Syntax Easy-to-Use

const { Linear, Bezier, CatmullRom } = Interpolation; // Hooray, use the shorthand

t.interpolation(Bezier);

// Easing Syntax Easy-to-Use

const { Quadratic } = Easing;

t.easing(Quadratic.InOut);
```

#### New Easing/Physics
NOTE: For [new physics-easing](https://github.com/michaelvillar/dynamics.js#usage) take a look at link
