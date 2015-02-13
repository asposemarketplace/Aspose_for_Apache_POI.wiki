### Aspose.Slides

```
//Show date time placeholder
sourcePres.getHeaderFooterManager().setDateTimeVisible(true);

//Show the footer place holder
sourcePres.getHeaderFooterManager().setFooterVisible(true);

//Show Slide Number
sourcePres.getHeaderFooterManager().setSlideNumberVisible(true);

//Set the  header footer visibility on Title Slide
sourcePres.getHeaderFooterManager().setVisibilityOnTitleSlide(true);

sourcePres.getHeaderFooterManager().setFooterText("Aspose Slides");
```

### Apache POI SL

```
//presentation-scope headers / footers
HeadersFooters hf = ppt.getSlideHeadersFooters();
hf.setSlideNumberVisible(true);
hf.setFootersText("Created by POI-HSLF");
```

[![Download](http://cdn.aspose.com/Images/marketplace/free-download-icon-aspose-mp.png)](https://asposeapachepoi.codeplex.com/downloads/get/1428637)