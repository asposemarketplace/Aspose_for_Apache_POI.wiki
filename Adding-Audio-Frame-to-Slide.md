### Aspose.Slides

```
//Instantiate the presentation
PresentationEx pres = new PresentationEx();
        
//Access the presentation slide
SlideEx slide = pres.getSlides().get_Item(0);
        
//Add Smart Art Shape
SmartArtEx smart = slide.getShapes().addSmartArt(0, 0, 400, 400, SmartArtLayoutTypeEx.BasicBlockList);

//Saving presentation
pres.save("data/AsposeSmartArt.pptx",com.aspose.slides.SaveFormat.Pptx);

//Load the desired the presentation
//pres = new PresentationEx("data/AsposeSmartArt.pptx");

//Traverse through every shape inside first slide
for (ShapeEx shape : pres.getSlides().get_Item(0).getShapes())
{
    //Check if shape is of SmartArt type
    if (shape instanceof SmartArtEx)
    {
        //Typecast shape to SmartArtEx
		System.out.println("Shape Found");
		SmartArtEx smartArt = (SmartArtEx) shape;
    }
}

```

**Download** [Source Code](https://github.com/asposemarketplace/Aspose_for_Apache_POI/releases/download/untagged-89ceb3d6c3cf6c0b8b70/Adding.Audio.Frame.to.Slide.Aspose.Slides.zip)