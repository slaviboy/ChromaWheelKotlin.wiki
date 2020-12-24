Welcome to the ChromaWheelKotlin wiki!

Chroma wheel is rotating wheel where similar darker and lighter colors of the selected color are generated and can be selected.

<br><br>
<img src="https://github.com/slaviboy/ChromaWheelKotlin/blob/master/screens/2.png" alt="Image" width="795px" height="auto" />  
**(image1)**

The chroma wheel is made out of **color block** and **color space** as seen on (image1). The color blocks are represented as path drawn on the view canvas, the path is rotated around the center of the view. The color space is the empty space between the color blocks. Both color block and color space are determined by their degrees, as we all know a circle has 360° and that is what determines their size.

## Circle Radius
<br><br>
<img src="https://github.com/slaviboy/ChromaWheelKotlin/blob/master/screens/3.png" alt="Image" width="620px" height="auto" />  
**(image2)**

There are two circle radius that determine the overall size of the color blocks as seen on (image2). Both radii are set as percentage of the minimum half device size and are in a range [0,1], that way 0=0%, 0.5=50%, 1=100%... For example if the width of the device is 720px and height of the device is 1080px, the minimum half size is min(720px/2, 1080px/2) = (360px,540px) = 360px. Then this is the main radius with size 360px, and the small and big radii are set as percentage of that radius, for example if value **bigCircleRadius** is 0.5, then its 360px * 0.5 = 180px.

## Determine degrees
<br><br>
<img src="https://github.com/slaviboy/ChromaWheelKotlin/blob/master/screens/4.png" alt="Image" width="620px" height="auto" />  
**(image3)**

To determine how many degrees are needed per color block and the color space we use the variable **numberOfChromaColors**, that shows how many chroma colors should be drawn and the overall degrees of the color block and space as seen on (image3). For example if we have 3 chroma colors, that includes the selected color as well. As we all know the total degrees of a full circle is 360°, if we divide it to the number of chroma colors we get how many degrees a color pack is made out of. A color pack is the sum of color block and color space, after that we can determine how many degrees is one color block. The variable **spaceBetweenColorBlocks** determins the number of degree the empty space between each two color block would be, it is set as percentage of the color block and is a range [0,1], that way 0=0%, 0.5=50%, 1=100%... That means since the color block is 100%, then its value is 1. And as seen on the image above to determine the percentage of the block and the empty space we divide the degrees of the color pack to (1 + spaceBetweenColorBlocks), that 1 is that 100% for the color block.

## Generate Paths
All color blocks are drawn as [Path](https://developer.android.com/reference/android/graphics/Path), that is rotated around the view center and with different color. To isolate the path for the color blocks from the overlay shadow, we need to do a few steps

<br><br>
<img src="https://github.com/slaviboy/ChromaWheelKotlin/blob/master/screens/5.png" alt="Image" width="520px" height="auto" />  
**(image4)**

First we create both small and big circles as separate paths using the view center as center of the circles named **bigCirclePath** and **smallCirclePath**. After that we create the path for the overlay shadow named **overlayShadowPath** using the path operation **[Path.Op.XOR](https://developer.android.com/reference/android/graphics/Path.Op)** and the paths for the circle, that way we get the exclusive-or the two paths as seen on (image4).

<br><br>
<img src="https://github.com/slaviboy/ChromaWheelKotlin/blob/master/screens/6.png" alt="Image" width="520px" height="auto" />  
**(image5)**  

Second we to get the path segment for the color block, that is then used to draw all color block by rotating the path around the view center. To seprate the path we create a path of triangle with one of the point going through the center of the view the other point always match the center of the view horizontally so it matches the x value of the view center, for the Y value we give value center of the view - twice the radius of the big circle as seen on (image5). We then rotate that point around the view center and to match the same degree as the **degreesPerColorBlock**. We use the triangle path and the overlayShadowPath and apply the path operation **[Path.Op.INTERSECT](https://developer.android.com/reference/android/graphics/Path.Op)**, that way it intersect the two paths. We save the newly formed path with the variable name **colorBlockPath**.

We generate the paths only when needed, since it is expensive operation and it should not be executed inside the **onDraw** method every time the method is called.

## Draw
<br><br>
<img src="https://github.com/slaviboy/ChromaWheelKotlin/blob/master/screens/7.png" alt="Image" width="720px" height="auto" />  
**(image6)** 

To draw the path as with every other view we override the **onDraw()** method, where we have access to the canvas for the view. We draw the **colorBlockPath** path multiple times but each time we change the rotation of the path using a transformation **[Matrix](https://developer.android.com/reference/android/graphics/Matrix)** as seen on (image6).

When the drawing is done the variable **colorBlockStrokeColor** is used to set the stroke color for all color blocks, if the variable **useStrokeForFirstBlockOnly** is true then that stroke is applied only to the first color block, where the current selected color is located. When the variable **strokeColorDifference** is not 0, this value is used to create a separate darker or lighter stroke color for each color block, instead of using single stroke color for all color blocks. This value is used as the difference of the **L-lightness** value of the **HSL(Hue,Saturation,Lightness) color model.

## Detect Click
<br><br>
<img src="https://github.com/slaviboy/ChromaWheelKotlin/blob/master/screens/8.png" alt="Image" width="720px" height="auto" />  
**(image7)**  

It is vey important to be able to detect clicks under any color block and ignore clicks under the empty area. First we need to determine if the click was made over the overlay shadow, we can do that by checking the distance from the view center and the position of the finger when the click was made. As seen on (image7) we need to check if the distance **r** is in the range [r1,r2] if the condition was met then the click was made inside the overlay shadow.
  
<br><br>
<img src="https://github.com/slaviboy/ChromaWheelKotlin/blob/master/screens/9.png" alt="Image" width="720px" height="auto" />  
**(image8)**  

Next we need to find if the angle between the finger and the view center, and check if it matches the angle of any color block. To do that we first get the angle range [b,a] = [50°,130°] of the first color block as seen on (image8). As we know that the center of the first color block is at 90°, that means to get the end degrees **b** and **a**, we have to add and subtract the half the degrees per color block that is 40°, which leads to end degrees b=50° and a=130°. 

Now we need to make sure that the lowest value of the range is 0°, to do that we need to subtract the b value from the range [rangeMin,rangeMax] = [b-b,a-b] = [0°,80°]. As we found the range, we can now check if the angle between the finger and the view center is in that range, if that the case the finger was over existing color block.

As seen on the image above, the angle between the finger and the view center is **c=310°**, now we need to also subtract **b** from c to get the actual angle after the subtraction. The angle is (c-b) = 310°-50° = 260°. To get the actual range value we need to get the module of the **range % degreesPerColorPack = 260° % 120° = 20°**.

Finally we need to check if the rangeValue=20° is inside the range [rangeMin,rangeMax] = [0°,80°], if that is the case then the finger was over existing color block. Since 0° < 20° < 80°, that means that that existing color block was clicked. To get the index of the color block we have to divide **(angle / degreesPerColorPack)** .

## Animation  
<br><br>
<img src="https://github.com/slaviboy/ChromaWheelKotlin/blob/master/screens/10.png" alt="Image" width="720px" height="auto" />  
**(image9)** 

To animate the chroma wheel by rotating it when a color block is clicked, we use [ValueAnimator](https://developer.android.com/reference/android/animation/ValueAnimator) that helps create a smooth animations. By changing the property **startAngle**, we set the start angle from where the color blocks start to be drawn on canvas, usually the start angle is **startAngle = -degreesPerColorBlock / 2f**. The duration of the animation is determined by the property **animationDuration** which is showing the time it takes for the the rotating animation is milliseconds(ms). If the duration is set to 0, no animation is executed and only the lists with colors are rotated using the method **[Collections.rotate()](https://developer.android.com/reference/java/util/Collections)**. When the duration is bigger than 0  the animation is executed and the list with colors are rotated.

_**Important!!!**_  
Its very important to call the method **destroyAnimation()** in case the activity or fragment got destroyed before the animation had finished to prevent memory leaks!! Usually what you have to do is cancel the animation at onPause() method of the activity or fragment.

```kotlin
override fun onPause() {
    super.onPause()

    // destroy the animation to prevent memory leak
    chromaWheelView.destroyAnimation()
}
```

## Properties

Bellow is a list with all available properties, that can be set either using xml or kotline/java.

* **numberOfChromaColors** shows the number of color blocks that will be drawn
* **spaceBetweenColorBlocks** shows the space between the color blocks as percentage of the block it self [0,1] 0=0%, 0.5=50%, 1=100%
* **bigCircleRadius** radius of the big circle as percentage of the minimum half device size 
* **smallCircleRadius** radius of the small circle as percentage of the minimum half device size
* **colorBlockStrokeColor** stroke color for all color blocks
* **strokeColorDifference** if stroke colors should be generated for each color block, and that value determines the L difference (HSL-model)
* **selectedColor** selected color, after which the other similar darker and lighter colors are generated
* **overlayShadowColor** color of the overlay shadow, if it is Color.Transparent no shadow is drawn
* **animationDuration** duration of the rotating animation
* **useStrokeForFirstBlockOnly** if stroke should be set only for the first block where the current selected color is located

To create the view use the code below and paste it in your xml  
```xml
<com.slaviboy.chromawheel.ChromaWheelView
    android:id="@+id/chroma_wheel_view"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:animationDuration="1000"
    app:bigCircleRadius="0.6"
    app:numberOfChromaColors="5"
    app:overlayShadowColor="#83040404"
    app:selectedColor="#2578C1"
    app:smallCircleRadius="0.4" />
```

To edit the properties in real time use Kotlin/Java, but first you need to access the view by its id. Below is the code on how to change the properties of the chrome wheel and add listener to detect when the user click on color block, to change the currently selected color.

```kotlin

// get the view by id
val chromaWheelView = findViewById(R.id.chroma_wheel_view)

// attach listener todetect when the user selects new color block
chromaWheelView.setOnColorSelectedListener { view, clickedBlockIndex ->
    // here you can
}

// change properties
chromaWheelView.selectedColor = Color.rgb(25, 122, 51)

```