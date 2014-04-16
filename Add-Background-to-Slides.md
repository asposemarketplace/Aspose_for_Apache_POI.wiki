### Apache POI SL

```
SlideMaster master = ppt.getSlidesMasters()[0];

Fill fill = master.getBackground().getFill();
int idx = ppt.addPicture(new File("data/background.jpg"), Picture.JPEG);
fill.setFillType(Fill.FILL_PICTURE);
fill.setPictureData(idx);
```

### Aspose.Slides

```
//Accessing a slide using its slide position
Slide slide = pres.getSlideByPosition(1);

//Disable following master background settings
slide.setFollowMasterBackground(false);

//Setting the fill type of the background to picture
slide.getBackground().getFillFormat().setType(FillType.Picture);

//Creating a picture object that will be used as a slide background
Picture pic = new Picture(pres , ImageIO.read(new File("data/background.jpg")));

//Adding the picture object to pictures collection of the presentation
//After the picture object is added, the picture is given a unique picture Id
int picId = pres.getPictures().add(pic);

//Setting the picture Id of the slide background to the Id of the picture object
slide.getBackground().setPictureId(picId);
```

**Download** [Source Code](https://github.com/asposemarketplace/Aspose_for_Apache_POI/releases/download/Slides-vs-SL-1.0/Add.Background.Aspose.Slides.vs.Apache.POI.SL.zip)