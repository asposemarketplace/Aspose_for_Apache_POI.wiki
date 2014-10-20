### Aspose.Slides

```
//Instantiate a Presentation object that represents a PPT file
Presentation pres = new Presentation();

//Setting Password
pres.getProtectionManager().encrypt("pass");

//Save your presentation to a file
pres.save("data/AsposeProtection.pptx", com.aspose.slides.SaveFormat.Pptx);
```

**Download** [Source Code](https://asposeapachepoi.codeplex.com/downloads/get/921043)

For More Examples, Please Visit [Aspose Docs](http://www.aspose.com/docs/display/slidesjava/Programmers+Guide)