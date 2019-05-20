This page is a scratchpad to list Ideas about the future of this Project.

## Option 1
- Clean up / partially reimplement the existing Dafny VSCode Server part according to the list from [Codebase-Improvements](Codebase-Improvements)
- Add new Features to this cleaned up code base

[Overview of current architecture](https://github.com/DafnyVSCode/Dafny-VSCode#architecture)

### Pros:	
- Probably faster results, as we improve/extend the currently (mostly working) VSCode Plugin.

### Cons:
- The implementation is still suboptimal: we still have a proprietary API between the DafnyServer C# Part and the VSCode Language Server. This may also lead to caching issues.
- This is also mostly bound to VSCode.


## Option 2
- Implement a new LSP based Language Server in C#, which is closer to the Dafny Source.
- This supersedes some of the Dafny Language Server and also Dafny VSCode Server part (see current architecture).

(Most modern languages (e.g. Go) have implemented this more or less as part of their core).

### Pros:
- Clean new implementation (with caching etc.) that also allows additional features more easily
- Single Backend and easy to add for other IDEs (e.g. Eclipse, vim, Sublime, [Visual Studio](https://docs.microsoft.com/en-us/visualstudio/extensibility/adding-an-lsp-extension?view=vs-2019); see [overview](https://langserver.org/#implementations-client))
- Probably more stable than the current Dafny parsing done in the VSCode-Plugin (mostly based on pattern matching)

### Cons:
- More initial effort
- Requires a full new implementation before it can be used
