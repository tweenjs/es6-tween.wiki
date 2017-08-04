# Global TWEEN

```javascript
import TWEEN, { Tween, Easing, Interpolation, autoPlay } from 'es6-tween';

autoPlay(true); // TWEEN auto-runs the loop-frames

// Interpolation Syntax Easy-to-Use

const { Linear, Bezier, CatmullRom } = Interpolation; // Hooray, use the shorthand

t.interpolation(Bezier);

// Easing Syntax Easy-to-Use

const { Quadratic } = Easing;

t.easing(Quadratic.InOut);
```
