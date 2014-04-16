### Apache POI SL

```
SlideShow ppt = new SlideShow();

Slide slide = ppt.createSlide();

// Line shape
Line line = new Line();
line.setAnchor(new java.awt.Rectangle(50, 50, 100, 20));
line.setLineColor(new Color(0, 128, 0));
line.setLineStyle(Line.LINE_DOUBLE);
slide.addShape(line);

// TextBox
TextBox txt = new TextBox();
txt.setText("Hello, World!");
txt.setAnchor(new java.awt.Rectangle(300, 100, 300, 50));

// use RichTextRun to work with the text format
RichTextRun rt = txt.getTextRun().getRichTextRuns()[0];
rt.setFontSize(32);
rt.setFontName("Arial");
rt.setBold(true);
rt.setItalic(true);
rt.setUnderlined(true);
rt.setFontColor(Color.red);
rt.setAlignment(TextBox.AlignRight);

slide.addShape(txt);

// Autoshape
// 32-point star
AutoShape sh1 = new AutoShape(ShapeTypes.Star32);
sh1.setAnchor(new java.awt.Rectangle(50, 50, 100, 200));
sh1.setFillColor(Color.red);
slide.addShape(sh1);

// Trapezoid
AutoShape sh2 = new AutoShape(ShapeTypes.Trapezoid);
sh2.setAnchor(new java.awt.Rectangle(150, 150, 100, 200));
sh2.setFillColor(Color.blue);
slide.addShape(sh2);

FileOutputStream out = new FileOutputStream("data/ImageInSlides_Apache.ppt");
ppt.write(out);
out.close();
```

### Aspose.Slides

```
//Instantiate a Presentation object that represents a PPT file
Presentation pres = new Presentation("data/presentation.ppt");

//Accessing a slide using its slide position
Slide slide = pres.getSlideByPosition(1);

//===========================================================
// Plain Line
//===========================================================
//Adding a line shape into the slide with its start and end points
slide.getShapes().addLine(new Point(1000, 2000), new Point(4700, 2000));
 
//===========================================================
// Adding Simple Ellipse in the Slide
//============================================================
//Adding an ellipse shape into the slide by defining its X,Y postion, width and height
slide.getShapes().addEllipse(1200, 1200, 1000, 2000);
   
//============================================================
// Adding Simple Rectangle in the Slide
//============================================================
//Accessing a slide using its slide position
slide = pres.getSlideByPosition(1);

//Adding a rectangle shape into the slide by defining its X,Y position, width and height
slide.getShapes().addRectangle(500, 1600, 1500, 1000);

//===========================================================
// Arrow Shaped Line
//============================================================
//Adding a line shape into the slide with its start and end points
Shape shape = slide.getShapes().addLine(new Point(1000, 3000), new Point(4700, 3000));

//Setting the fore color of the line to blue
shape.getLineFormat().setForeColor(Color.blue);

//Setting the width of the line to 10
shape.getLineFormat().setWidth((byte)10);

//Setting the line style to thick between thin
shape.getLineFormat().setStyle(LineStyle.ThickBetweenThin);

//Setting the dash style of the line to dash
shape.getLineFormat().setDashStyle(LineDashStyle.Dash);

//Setting the style of the starting point of the line to oval
shape.getLineFormat().setBeginArrowheadStyle(LineArrowheadStyle.Oval);

//Setting the style of the ending point of the line to open
shape.getLineFormat().setEndArrowheadStyle(LineArrowheadStyle.Open);
   
//===========================================================
// Adding Formatted Ellipse in the Slide
//============================================================
//Adding an ellipse shape into the slide by defining its X,Y postion, width and height
shape = slide.getShapes().addEllipse(3000, 1200, 1000, 2000);

//Setting the fill type of the ellipse to gradient
shape.getFillFormat().setType(FillType.Gradient);

//Setting the color type of the gradient to two colors
shape.getFillFormat().setGradientColorType(GradientColorType.TwoColors);

//Setting the background color of the ellipse to red
shape.getFillFormat().setBackColor(Color.red);

//Setting the foreground color of the ellipse to blue
shape.getFillFormat().setForeColor(Color.blue);

//Setting the fill angle of the gradient to 90
shape.getFillFormat().setGradientFillAngle((byte)90);

//Setting the rotation of the ellipse to 45 degrees
shape.setRotation((byte)45);

//Setting the foreground color of the ellipse lines
shape.getLineFormat().setForeColor(Color.yellow);

//============================================================
// Adding Formatted Rectangle to Slide
//============================================================
//Adding a rectangle shape into the slide by defining its X,Y position, width and height
shape = slide.getShapes().addRectangle(3500, 1600, 1500, 1000);

//Setting the fill type of the rectangle to pattern
shape.getFillFormat().setType(FillType.Pattern);

//Setting the pattern style to sphere
shape.getFillFormat().setPatternStyle(PatternStyle.Sphere);

//Setting the background color of the rectangle to light gray
shape.getFillFormat().setBackColor(Color.gray);

//Setting the foreground color of the rectangle to yellow
shape.getFillFormat().setForeColor(Color.yellow);

//Setting the foreground color of the rectangle lines to blue
shape.getLineFormat().setForeColor(Color.blue);

//Setting the width of the rectangle lines in points
shape.getLineFormat().setWidth((byte)10);

//Setting the line style of the rectangle to thick thin
shape.getLineFormat().setStyle(LineStyle.ThickThin);

//Writing the presentation as a PPT file
pres.write("data/ImageInSlides_Aspose.ppt");
```

**Download** [Source Code](https://github.com/asposemarketplace/Aspose_for_Apache_POI/releases/download/Slides-vs-SL-1.0/Add.Images.to.Slides.Aspose.Slides.vs.Apache.POI.SL.zip)