A series of helpful tips to prevent data corruption in our project.

## General rule: run a local cook and review the cook log for new warnings before committing. Issues caught individually are easier to fix.

**NOTE:** You can both cook and package separately. See at the top of the engine, click Platforms and select either Cook Content or Package Project and select Windows. Think of cooking like checking if the build will actually work, without exporting any files.

Issues related to data corruption can be found when you cook content. Check the log, which appears in-engine, or can be found at `C:\Users\[username]\AppData\Roaming\Unreal Engine\AutomationTool\Logs\C+Program+Files+Epic+Games+UE_5.7\`

## **Tips:**

### Deleting assets without fixing references first:
This is the root cause of many corrupt file related issues. It can cause ghost references and errors that could only reveal themselves at cook time. Always use the Reference Viewer (right click on an asset, select Reference Viewer) before deleting anything. If something references the asset you're about to delete, fix those references first, then delete.

### Deleting C++ properties while Blueprints still have values assigned:
When a programmer removes a UPROPERTY, any Blueprint that had a value set in Class Defaults retains a ghost reference forever. Programmers should always open affected Blueprints, clear the value, and save before removing the property from code.

### Mismatched or uncommitted .uasset files via Git:
Corrupt files can be caused by a bad Git pull. Assets can appear normal on your disk but contain corrupt data after a bad sync. Double check that you’re pushing and pulling appropriate data, and that you’re keeping assets together if they reference each other and contain changes.

### Leaving placeholder or temporary asset references in committed work: 
Temporary materials or test assets assigned to actors or Blueprints must point to real assets before committing. A non-existent reference in a committed asset will become a warning in every cook/package and could cause further issues.


## **Vocab**

_Cook_: The process of converting the project's raw assets into a format for actually playing. Files get compressed and shaders get compiled and lots of other stuff happens. The output is a group of files in Saved/Cooked.

_Package_: The process of taking those cooked files and bundling them into a build. This includes executables, .pak files, and other files that can actually be run without the editor.
