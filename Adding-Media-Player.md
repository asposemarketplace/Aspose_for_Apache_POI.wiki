### Aspose.Slides

```
//Create empty presentation instance
PresentationEx newPptx = new PresentationEx();

//Adding the Media Player ActiveX control
ControlEx movieControl = newPptx.getSlides().get_Item(0).getControls().addControl(ControlTypeEx.WindowsMediaPlayer, 50, 50, 550, 300);

//Access the Media Player ActiveX control and set the video path
movieControl.getProperties().set_Item("URL", "C:\\Wildlife.wmv");
      
//Save the Presentation
newPptx.save("data/AsposeMediaPlayer.pptx", SaveFormat.Pptx); 
```

**Download** [Source Code](https://github.com/asposemarketplace/Aspose_for_Apache_POI/releases/download/More-Features-in-Aspose.Slides-v1.1/Adding.Media.Player.Aspose.Slides.zip)