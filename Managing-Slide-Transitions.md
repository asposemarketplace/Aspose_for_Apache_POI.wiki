### Aspose.Slides

```
//Instantiate a Presentation object that represents a PPT file
Presentation pres = new Presentation("data/presentation.ppt");

//Accessing a slide using its slide position
Slide slide = pres.getSlideByPosition(1);

//Setting the slide transition effect to fade
slide.getSlideShowTransition().setEntryEffect(SlideTransitionEffect.Fade);

//Writing the presentation as a PPT file
pres.write("data/AsposeTransition.ppt");
```

**Better Transition**
```
//Instantiate a Presentation object that represents a PPT file
Presentation presentation = new Presentation("data/presentation.ppt");

//Accessing a slide using its slide position
Slide slide1 = presentation.getSlideByPosition(1);

//Setting the slide transition effect to fade
slide1.getSlideShowTransition().setEntryEffect(SlideTransitionEffect.Fade);

//Setting the speed of slide transition to slow
slide1.getSlideShowTransition().setSpeed(SlideTransitionSpeed.Slow);

//Setting the transition to advance on click
slide1.getSlideShowTransition().setAdvanceOnClick(true);

//Setting the transition to advance after a specfic time period
slide1.getSlideShowTransition().setAdvanceOnTime(true);

//Setting the advance time for the transition
slide1.getSlideShowTransition().setAdvanceTime((byte)5);

//Writing the presentation as a PPT file
presentation.write("data/AsposeTransition2.ppt");
```


**Download** [Source Code](https://github.com/asposemarketplace/Aspose_for_Apache_POI/releases/download/More-Features-in-Aspose.Slides-v1.1/Managing.Slide.Transitions.Aspose.Slides.zip)