### Aspose.Email

```
// Load the Outlook PST file
String pstFileName = "data/archive.pst";
PersonalStorage pst = PersonalStorage.fromFile(pstFileName);

// Get the Display Name of the PST file
System.out.println("Display Name: " + pst.getDisplayName());

// Get the folders information
FolderInfoCollection folderInfoCollection = pst.getRootFolder().getSubFolders();
// Browse through each folder to display folder name and number of messages
for (int i = 0; i < folderInfoCollection.size(); i++)
{
    FolderInfo folderInfo = (FolderInfo) folderInfoCollection.get_Item(i);
    System.out.println("Folder: " + folderInfo.getDisplayName());
    System.out.println("Total items: " + folderInfo.getContentCount());
    System.out.println("Total unread items: " + folderInfo.getContentUnreadCount());
    System.out.println("-----------------------------------");
}
```

**Download** [Source Code](https://github.com/asposemarketplace/Aspose_for_Apache_POI/releases/download/More-Features-in-Aspose.Email-v1.0/Read.Outlook.Storage.PST.Aspose.Email.zip)

[For More Examples, Please Visit **Aspose Docs**](http://www.aspose.com/docs/display/emailjava/Programmers+Guide)