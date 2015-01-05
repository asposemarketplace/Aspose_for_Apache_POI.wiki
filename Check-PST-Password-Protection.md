### Aspose.Email

```
if (pst.getMessageStoreProperties().contains(MapiPropertyTag.PR_PST_PASSWORD))
{
    long passwordHash = pst.getMessageStoreProperties().get_Item(MapiPropertyTag.PR_PST_PASSWORD).getLong();
    return passwordHash != 0;
}
```

**Download** [Source Code](https://asposeapachepoi.codeplex.com/downloads/get/1381611)