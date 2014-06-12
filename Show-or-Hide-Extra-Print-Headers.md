### Aspose.Email

```
MailMessage message = MailMessage.load("data/message.eml");
String encodedPageHeader = "<div><div class=3D'page=Header'>&quot;Panditharatne, Mithra&quot; &lt;mithra=2Epanditharatne@cibc==2Ecom&gt;<hr/></div>";

int saveOptions =  MailMessageSaveOptions.HideExtraPrintHeader;
message.save("data/AsposeHideExtraHeaders.mhtml", MailMessageSaveType.getMHtmlFormat(), saveOptions);
```

**Download** [Source Code](https://github.com/asposemarketplace/Aspose_for_Apache_POI/releases/download/More-Features-in-Aspose.Email-v1.0/Show.Hide.Print.Headers.Aspose.Email.zip)

[For More Examples, Please Visit **Aspose Docs**](http://www.aspose.com/docs/display/emailjava/Programmers+Guide)