Here's a short list of technical limitations to keep an eye out for when using FlippyJS:

### Don't animate parent and child together:
Since FlippyJS uses transforms for animations, children of the animated object will also be animated.  If you ask FlippyJS to animate both a parent and its child, it will apply the transform twice, leading to odd results.