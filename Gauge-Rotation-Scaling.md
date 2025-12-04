
This is an explanation of how to come up with formulas for rotating a needle image in relation to static gauge scale markings so that the needle position corresponds to the value being indicated.  For example showing speed on round gauge, so the needle points to the correct markings on the gauge for any given speed.


Notes:
- Examples here use a TP global Value for testing with the name/id of "**test.dynamic_icon_value_1**". If you download the example(s), you would need to create/have this Value defined in the TP Values tab.
I use a TP Slider with a "Set Value" connector to change the value for testing.
- To dowload plain-text files like **.tpb** (TP button) or **.svg** (images) you may need to  right-click on the links and select "Save As..." in your browser. Otherwise your browser may just display the image or plain-text version instead.

---

## Non-Linear Scales

Some gauges may have non-linear scales/needle movement.  Consider this typical airspeed gauge (ASI):

<img src="examples/gauge-scaling/asi.svg" />

If you look carefully, you can see that the tick marks get closer together as the values get larger, especially past 160 knots.
Also the distance between "0" at the top of the gauge and 40 knots is not proportional to the spacing between 40 and 60 (20 knots would put the needle at the top).

If we used the same scaling to convert knots to degrees of rotation throughout the range of this gauge, it will come out wrong for most of the actual values, meaning the needle won't line up properly with the gauge markings.

In this particular gauge the spacing between 40 and 160 knots is fairly consistent, but that scaling value will not work below 40 or over 160 knots, so we'd have to create exceptions for those value ranges with different scaling values (eg. "if speed < 40 then use formula A, else if speed < 160 use formula B, else use formula C").

Or instead we can try to cover all the possible values with a formula!  What we're looking for is called a "polynomial regression."

"Polynomial regression fits a polynomial equation to your data points. It's useful when the relationship between variables is non-linear and can't be adequately modeled by a straight line." <br>
&dash; https://regression.tools/polynomial

In this case our data points are the speed values we need to indicate (in the range of 0 - 200) and the degrees of needle rotation required for each speed value (so that the needle lines up with the proper gauge markings).

To collect this data, the simplest method (arguably) is to measure angles directly on our gauge image. For example how many degrees from zero (top/North) is the 40 knot mark?
We don't need every possible speed value, but a good sampling, and especially at the points where the scale obviously changes, like below 40 and above 160 knots.

I used the "measure" tool in [Inkscape](https://inkscape.org/) to come up with the angles.  I'm not sure it's the simplest method, but it works (there are some screenshots below).

Here's the table of samples I collected:
```
Speed, Angle
0,     0
40,    36
70,    90
115,   180
120,   190
140,   228
160,   264
180,   288
200,   312
```

Now we can use this table to try and find a regression formula that most closely matches our data points. It might not be perfect, but hopefully close enough.

You can find many online calculators be searching for "Polynomial Regression Calculator".
For example let's use https://regression.tools/polynomial where you can directly paste the data values from the table above and hit the "Process Data" button.

This will generate a graph showing the data points we entered as blue dots and a red line showing the generated regression solution. If you kept the default setting of 2 for "Polynomial Degrees" then this red line it's going to match our points very well.

<a href="examples/gauge-scaling/regression-asi-2deg.png"><img src="examples/gauge-scaling/regression-asi-2deg.png" width="364" style="background-color: white;" /></a>

But if we change the "Polynomial Degrees" setting to 3, things looks much better!

<a href="examples/gauge-scaling/regression-asi-3deg.png"><img src="examples/gauge-scaling/regression-asi-3deg.png" width="364" style="background-color: white;" /></a>

And if we scroll down to the results section we get our formula as the "Polynomial Equation"

`y = -0.7332 + 0.4309 × x + 0.0156 × x^2`

So here the result `y` is the degrees of rotation needed to represent the speed value `x` on our gauge.

So we have a single-formula solution we can use as our needle rotation scaling value which should look good at all values the gauge can indicate!

### Spreadsheet Calculator

Another way to calculate the regression is using a spreadsheet program like Excel or Google Sheets. In spreadsheet parlance this is referred to as a "trend line" and usually visualized as a graph.

I've prepared a Google Sheet as an example using data from the airspeed gauge (there are more data points than the simplified example above):<br />
https://docs.google.com/spreadsheets/d/18nn9GtymdCHJvAfGWUKdL_rumyFZxGSNzfOZtygaLjE <br />
(To make changes in the spreadsheet, create your own private copy.)

(You can find instructions for Excel in this related Mathematics StackExchange answer:<br />
https://math.stackexchange.com/questions/1117541/program-to-find-closest-function-to-fit-arbitrary-data/1118543#1118543 )

In the first chart on the Google Sheet example you can see a curve similar to the ones shown above, data points plotted vs. a polynomial regression solution. The resulting formula is displayed in the chart legend.

The trend line options (like polynomial degrees) can be adjusted by double-clicking on the chart, the selecting "Customize" tab in the chart editor, then expand "Series", and scroll down to the checked "Trendline" option.  You can also play with different ways to calculate the trend line (Linear, for example).

### Applying the Math

Time to translate what we learned to an actual working gauge dynamic image. I've prepared an example button using the ASI gauge images.

The gauge itself is very simple and only needs 2 images: the background with the scale and the rotating needle.

<a href="examples/gauge-scaling/event-flow-asi-test.png"><img src="examples/gauge-scaling/event-flow-asi-test.png" width="712" style="background-color: white;" /></a>

Basically, as it explains in the comments, I took the formula from the "trend line" graph in the spreadsheet and applied it to the "speed" input value.
Only a few adjustments are necessary due to syntax differences, and in the end we need to translate the degrees to a percentage (due to how the DI transformation operator works).

The original formula from the spreadsheet looks like this:

`-2.25 + 0.423x + 0.016x^2 + -5.13E-05x^3`

The only changes we need to make are:
1) Substitute our variable for `x` in the formula, remembering to insert leading multiplication signs as needed.
2) Use `Math.pow()` function instead of `^` (up caret) in the formula (in JavaScript `^` means exponent, not power-of).
3) Convert the resulting degrees to percent (multiply by `100 / 360`).


Download the example buttons below.
One version uses a test TP Global Value as the input speed, and the other uses the default indicated airspeed state from the MSFS plugin.

- ASI Example Using Test Value: <a href="examples/gauge-scaling/DI_Gauge_ASI_Simple_2x2.tpb">DI_Gauge_ASI_Simple_2x2.tpb</a>
- ASI Using MSFS State Value: <a href="examples/gauge-scaling/MSFS_DI_Gauge_ASI_Simple_2x2.tpb">MSFS_DI_Gauge_ASI_Simple_2x2.tpb</a>

You'll also need these 2 images (you may need to adjust the file paths in the button image loading actions to match where you place the images on your computer):
- <a href="examples/gauge-scaling/asi_back.svg">asi_back.svg</a>
- <a href="examples/gauge-scaling/asi_hand.svg">asi_hand.svg</a>


## Measuring Angles With Inkscape

As mentioned, this may not be the simplest way to measure angles on an image. If you know of a better way, let me know.

[Inkscape](https://inkscape.org/) has a "measure" tool which, among other things, will display angles. It will (or can) snap to the center of an image, so if your gauge scale image is properly centered, that makes things simpler.
I'm no Inkscape expert and I've only used this tool a few times, so you may wish to search "Inkscape measure tool" for some general tutorials (I couldn't find one that covered angle measurements very well though).

Below are a couple of screenshots taken when measuring angles for the ASI gauge example above (click for larger versions).

Note that the measure tool will show angles in the range of -180 through 180, so negative angles need to be adjusted for our needs (just add 360 to any negative values).

Also the measure tool likes to default to the East direction as zero degrees, so you may need to do some further mental math to account for that.  For our needs, the angles need to be counted from zero being North.

<a href="examples/gauge-scaling/measure_asi_40.png"><img src="examples/gauge-scaling/measure_asi_40.png" width="256"/></a>
<a href="examples/gauge-scaling/measure_asi_70.png"><img src="examples/gauge-scaling/measure_asi_70.png" width="256"/></a>
<a href="examples/gauge-scaling/measure_asi_160.png"><img src="examples/gauge-scaling/measure_asi_160.png" width="256"/></a>
