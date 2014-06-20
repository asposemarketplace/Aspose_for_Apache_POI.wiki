### Apache POI - HSMF

```
MAPIMessage msg = new MAPIMessage("data/message.msg");
System.out.println("Text Body:"+ msg.getTextBody());
```

### Aspose.Email

```
MailMessage msg = MailMessage.load("data/message.msg", MessageFormat.getMsg());

System.out.println("Body:"+ msg.getBody());
System.out.println("Text Body:"+ msg.getTextBody());
System.out.println("Text Body HTML:"+ msg.getHtmlBody());
```

**Download** [Source Code](https://github.com/asposemarketplace/Aspose_for_Apache_POI/releases/download/Email-vs-HSMF-1.0/Extract.Message.Body.Aspose.Email.vs.Apache.POI.HSMF.zip)