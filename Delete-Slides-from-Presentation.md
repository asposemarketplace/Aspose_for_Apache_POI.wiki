### Apache POI SL

```
XMLSlideShow ppt = new XMLSlideShow(new FileInputStream("data/presentation.pptx"));

ppt.removeSlide(0); // 0-based index of a slide to be removed
```

### Aspose.Slides

```
//Instantiate a PresentationEx object that represents a PPTX file
PresentationEx pres = new PresentationEx("data/presentation.pptx");
pres.getSlides().removeAt(1); //Removing a slide using its index

// Removing slide using its reference
SlideEx slide = pres.getSlides().get_Item(0);
pres.getSlides().remove(slide);
```

**Download** [Source Code](https://github.com/asposemarketplace/Aspose_for_Apache_POI/releases/download/Slides-vs-SL-1.0/Delete.Slides.Aspose.Slides.vs.Apache.POI.SL.zip)