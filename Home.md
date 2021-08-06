Welcome to the FileChronicles wiki!

Sorry I have not had time to get to this yet but here is an example of creating, Moving and Deleting a file inside of a transaction

```csharp
await using var chronicler = Chronicler.Begin();
var createResult = await chronicler.Create("myFolder/myFile.txt", _fileContentsBytes, default);
var moveResult = await chronicler.Move("myFolder/myFile.txt", "myNewFolder/myNewFile.txt", default);
var deleteResult = await chronicler.Delete("myNewFolder/myNewFile.txt", default);
var commitResult = await chronicler.Commit();
```
