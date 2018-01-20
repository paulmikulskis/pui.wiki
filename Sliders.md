# Sliders
Sliders are an important part of many user interfaces.  There are four types of sliders in PUI.  There are four types of sliders.  `HorizontalContinuousSlider`, `HorizontalDiscreteSlider`, `VerticalContinuousSlider`, and `VerticalDiscreteSlider`.  

If a slider is *continuous*, this means the indicator (or button) on the slider can rest anywhere on the slider track.  If a slider is *discrete*, this means there are a user-defined amount of places on the slider track that the indicator can lie.  Intuitively, a *horizontal* slider goes from left to right, while a *discrete* slider goes up to down.  

**Important**: Just as with any PUI element, be sure to include the `this` keyword at the end of every instructor, which dictates that the desired PUI element be created for the current working PApplet.
___
### Key Parameters
**Every slider has some common features, listed below:**

- Every slider can be created at any (x,y) position on the canvas.
- Every slider has a default length of 100 pixels, and an indicator size of 15 pixels.

**Common (adjustable) parameters to all sliders:**

- length
- height
- indicator size, colour
- track colour, opacity
- display value box to show current value of slider
- a minimum value and maximum value of the slider track

The four different types of sliders have other parameters unique to their type, which are listed below in the documentation for each type of slider.

### HorizontalContinuousSlider
To create a `HorizontalContinuousSlider`, use one of the following constructors:

```HorizontalContinuousSlider(int sliderXPosition, int sliderYPosition, PApplet p)  

   HorizontalContinuousSlider(int sliderXPosition, int sliderYPosition, int indicatorSize, PApplet p)```

