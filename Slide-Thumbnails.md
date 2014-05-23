### Aspose.Slides

```
//Instantiate a PresentationEx class that represents the PPTX file
PresentationEx pres = new PresentationEx("presentation.pptx");

//Access the first slide
SlideEx sld = pres.getSlides().get_Item(0);

//Create a full scale image
BufferedImage image = sld.getThumbnail(1f, 1f);

//Save the image to disk in JPEG format
ImageIO.write(image,"jpeg",new File("thumbnail.jpg"));
```

**Download** [Source Code](https://github.com/asposemarketplace/Aspose_for_Apache_POI/releases/download/More-Features-in-Aspose.Slides-v1.1/Slide.Thumbnail.Aspose.Slides.zip)