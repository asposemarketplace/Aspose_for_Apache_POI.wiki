### Apache POI SL

```
// Convert the slides to PNG files
PPTX2PNG.main(new String[]{"presentation.pptx"});
```

### Aspose.Slides

```
//Instantiate a PresentationEx object that represents a PPTX file
PresentationEx pres = new PresentationEx("presentation.pptx");

//Instantiate the TiffOptions class
TiffOptions opts = new TiffOptions();

//Set Image Size
opts.setImageSize(new Dimension(500, 400));

//Save the prsentation to TIFF with specified image size
pres.save("Aspose_PPT-TIFF.tiff", SaveFormat.Tiff,opts);
```

**Download** [Source Code](https://github.com/asposemarketplace/Aspose_for_Apache_POI/releases/download/untagged-93eae029c8914e0eb808/Convert.Slide.to.Image.Aspose.Slides.vs.Apache.POI.SL.zip)