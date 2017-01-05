

# Show
![animation](https://cloud.githubusercontent.com/assets/7698209/21666249/8498245a-d32b-11e6-80c8-103ddec5c390.gif)

## Getting started
Just to openLoadAnimation (default ALPHAIN animation)
``` java
quickAdapter.openLoadAnimation();
```
we support 5 kind of animtation
```java
    /**
     * Use with {@link #openLoadAnimation}
     */
    public static final int ALPHAIN = 0x00000001;
    /**
     * Use with {@link #openLoadAnimation}
     */
    public static final int SCALEIN = 0x00000002;
    /**
     * Use with {@link #openLoadAnimation}
     */
    public static final int SLIDEIN_BOTTOM = 0x00000003;
    /**
     * Use with {@link #openLoadAnimation}
     */
    public static final int SLIDEIN_LEFT = 0x00000004;
    /**
     * Use with {@link #openLoadAnimation}
     */
    public static final int SLIDEIN_RIGHT = 0x00000005;
```

we also support custom animation
```java
quickAdapter.openLoadAnimation(new BaseAnimation() {
                            @Override
                            public Animator[] getAnimators(View view) {
                                return new Animator[]{
                                        ObjectAnimator.ofFloat(view, "scaleY", 1, 1.1f, 1),
                                        ObjectAnimator.ofFloat(view, "scaleX", 1, 1.1f, 1)
                                };
                            }
                        });
```
The default animation for each item only once, if you want to repeat the animation method can be called at

``` java
mQuickAdapter.isFirstOnly(false);
```
 >[**Welcome**](https://github.com/CymChad/BaseRecyclerViewAdapterHelper) |  [**New issue**](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/issues)