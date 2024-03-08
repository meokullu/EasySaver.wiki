EasySaver.BitmapFile is a package dependent on EasySaver.Common. 

![EasySaver.BitmapFile](https://github.com/meokullu/EasySaver/assets/4971757/4efbbd38-0683-4dba-ac5b-583f5acb1f9a)

### Listed Methods
#### Save()
Returns bool as result.
```
Save(Bitmap bitmap);
```
```
Save(Bitmap bitmap, string fileName);
```
```
Save(Bitmap bitmap, string fileName, NamingFormat namingFormat);
```
```
Save(Bitmap bitmap, string fileName, NamingFormat namingFormat, bool overwrite);
```
```
Save(Bitmap bitmap, string fileName, NamingFormat namingFormat, bool overwrite, bool renameIfExists);
```

#### SaveToFolder()
Returns bool as result.
```
SaveToFolder(Bitmap bitmap);
```
```
SaveToFolder(Bitmap bitmap, string folderName);
```
```
SaveToFolder(Bitmap bitmap, string folderName, string fileName);
```
```
SaveToFolder(Bitmap bitmap, string folderName, string fileName, NamingFormat namingFormat);
```
```
SaveToFolder(Bitmap bitmap, string folderName, string fileName, NamingFormat namingFormat, bool overwrite);
```
```
SaveToFolder(Bitmap bitmap, string folderName, string fileName, NamingFormat namingFormat, bool overwrite, bool renameIfExists);
```

#### SaveSafe()
Returns (bool, Exception?) as result. This tuple's first item indicates result of saving as true/false. Exception? can be used to understand the error.

```
SaveSafe(Bitmap bitmap);
```
```
SaveSafe(Bitmap bitmap, string fileName);
```
```
SaveSafe(Bitmap bitmap, string fileName, NamingFormat namingFormat);
```
```
SaveSafe(Bitmap bitmap, string fileName, NamingFormat namingFormat, bool overwrite);
```
```
SaveSafe(Bitmap bitmap, string fileName, NamingFormat namingFormat, bool overwrite = false, bool renameIfExists = true);
```

#### SaveToFolderSafe()
Returns (bool, Exception?) as result. This tuple's first item indicates result of saving as true/false. Exception? can be used to understand the error.
```
SaveToFolderSafe(Bitmap bitmap);
```
```
SaveToFolderSafe(Bitmap bitmap, string folderName);
```
```
SaveToFolderSafe(Bitmap bitmap, string folderName, string fileName);
```
```
SaveToFolderSafe(Bitmap bitmap, string folderName, string fileName, NamingFormat namingFormat);
```
```
SaveToFolderSafe(Bitmap bitmap, string folderName, string fileName, NamingFormat namingFormat, bool overwrite);
```
```
SaveToFolderSafe(Bitmap bitmap, string folderName, string fileName, NamingFormat namingFormat, bool overwrite, bool renameIfExists);
```