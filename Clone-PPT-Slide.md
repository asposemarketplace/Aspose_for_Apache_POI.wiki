### Aspose.Slides

```
//Instantiate PresentationEx class that represents a PPTX file
PresentationEx pres = new PresentationEx("presentation.pptx");

//Clone the desired slide to the end of the collection of slides in the same PPTX
SlideExCollection slds = pres.getSlides();
slds.addClone(pres.getSlides().get_Item(0));
```

**Download** [Source Code](https://github.com/asposemarketplace/Aspose_for_Apache_POI/releases/download/More-Features-in-Aspose.Slides-v1.0/Clone.Slide.Aspose.Slides.zip)