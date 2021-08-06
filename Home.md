Welcome to the FileChronicles wiki!

Sorry I have not had time to get to this yet but here is an example of creating, Moving and Deleting a file inside of a transaction

```csharp
await using var chronicler = Chronicler.Begin();
            var createResult = await chronicler.Create(sourceFile.FileName, _fileContentsBytes, default);
            var moveResult = await chronicler.Move(sourceFile.FileName, destinationFile.FileName, default);
            var deleteResult = await chronicler.Delete(destinationFile.FileName, default);
            var commitResult = await chronicler.Commit();
```
