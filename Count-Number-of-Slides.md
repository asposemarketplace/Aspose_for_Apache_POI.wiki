### Apache POI SL

```
SlideShow ppt = new SlideShow(new FileInputStream("presentation.ppt"));
System.out.println("Total Slides Count: " + ppt.getSlides().length);
```

### Aspose.Slides

```
//Instantiate a PresentationEx object that represents a PPTX file
PresentationEx pres = new PresentationEx("presentation.pptx");

System.out.println("Total Slides Count: " + pres.getSlides().getCount());
```

**Download** [Source Code](https://github.com/asposemarketplace/Aspose_for_Apache_POI/releases/download/untagged-93eae029c8914e0eb808/Count.Number.of.Slides.Aspose.Slides.vs.Apache.POI.SL.zip)