### Aspose.Slides

```
//Instantiate PresentationEx class that represents PPTX
PresentationEx pres = new PresentationEx("demo.pptx");

//Access first slide
SlideEx slide = pres.getSlides().get_Item(0);

ShapeEx shape= null;

//Iterate through the shapes and set a reference to the table found
for (int i = 0 ; i < slide.getShapes().getCount() ; i++)
{
    shape = slide.getShapes().get_Item(i);
    if (shape.getPlaceholder()!=null)
    {
        //Change the text of each placeholder
        ((AutoShapeEx)shape).getTextFrame().setText("This is Placeholder");
    }
}

//Write the PPTX to Disk
pres.write("AsposeReplaceTxt.pptx");
```

**Download** [Source Code](https://github.com/asposemarketplace/Aspose_for_Apache_POI/releases/download/More-Features-in-Aspose.Slides-v1.0/Replace.Text.in.Placeholder.Aspose.Slides.zip)