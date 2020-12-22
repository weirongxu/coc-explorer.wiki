## Highlight

### Custom highlight example

```vim
autocmd ColorScheme *
  \ hi CocExplorerNormalFloatBorder guifg=#414347 guibg=#272B34
  \ | hi CocExplorerNormalFloat guibg=#272B34
  \ | hi CocExplorerSelectUI guibg=blue
```

### Floating window

| Group name                   | Link to                | Description                |
| ---------------------------- | ---------------------- | -------------------------- |
| CocExplorerNormalFloat       | NormalFloat            | floating window background |
| CocExplorerNormalFloatBorder | CocExplorerNormalFloat | floating window border     |

### Other

| Group name            | Link to        | Description                           |
| --------------------- | -------------- | ------------------------------------- |
| CocExplorerSelectUI   |                | highlight for select UI on statusline |
| CocExplorerOmitSymbol | SpecialComment |                                       |
| CocExplorerLabel      | Label          | floating labeling attributes          |

### Source common

| Group name              | Link to    | Description |
| ----------------------- | ---------- | ----------- |
| CocExplorerTimeAccessed | Identifier |             |
| CocExplorerTimeModified | Identifier |             |
| CocExplorerTimeCreated  | Identifier |             |
| CocExplorerIndentLine   | Comment    |             |

### Buffer

| Group name                   | Link to   | Description |
| ---------------------------- | --------- | ----------- |
| CocExplorerBufferRoot        | Constant  |             |
| CocExplorerBufferExpandIcon  | Directory |             |
| CocExplorerBufferNameVisible | String    |             |
| CocExplorerBufferBufname     | Comment   |             |
| CocExplorerBufferModified    | Operator  |             |
| CocExplorerBufferBufnr       | Special   |             |
| CocExplorerBufferReadonly    | Operator  |             |
| CocExplorerBufferFullpath    | Comment   |             |

### File

| Group name                               | Link to                  | Description |
| ---------------------------------------- | ------------------------ | ----------- |
| CocExplorerFileRoot                      | Constant                 |             |
| CocExplorerFileRootName                  | Identifier               |             |
| CocExplorerFileExpandIcon                | Directory                |             |
| CocExplorerFileFullpath                  | Comment                  |             |
| CocExplorerFileFilename                  | Ignore                   |             |
| CocExplorerFileDirectory                 | Directory                |             |
| CocExplorerFileDirectoryExpanded         | CocExplorerFileDirectory |             |
| CocExplorerFileDirectoryCollapsed        | CocExplorerFileDirectory |             |
| CocExplorerFileLinkTarget                | Comment                  |             |
| CocExplorerFileGitStaged                 | Comment                  |             |
| CocExplorerFileGitUnstaged               | Operator                 |             |
| CocExplorerFileGitRootStaged             | Comment                  |             |
| CocExplorerFileGitRootUnstaged           | Operator                 |             |
| CocExplorerFileClip                      | Statement                |             |
| CocExplorerFileSize                      | Constant                 |             |
| CocExplorerFileReadonly                  | Operator                 |             |
| CocExplorerFileModified                  | Operator                 |             |
| CocExplorerFileDiagnosticError           | CocErrorSign             |             |
| CocExplorerFileDiagnosticWarning         | CocWarningSign           |             |
| CocExplorerFileFilenameDiagnosticError   | CocErrorSign             |             |
| CocExplorerFileFilenameDiagnosticWarning | CocWarningSign           |             |

### Git Filename Colors
| Group name                  | Link to                     | Description |
| --------------------------- | --------------------------- | ----------- |
| CocExplorerGitPathChange    |                             |             |
| CocExplorerGitContentChange |                             |             |
| CocExplorerGitRenamed       | CocExplorerGitPathChange    |             |
| CocExplorerGitCopied        | CocExplorerGitPathChange    |             |
| CocExplorerGitAdded         | CocExplorerGitPathChange    |             |
| CocExplorerGitUntracked     | CocExplorerGitPathChange    |             |
| CocExplorerGitUnmodified    | CocExplorerGitPathChange    |             |
| CocExplorerGitUnmerged      | CocExplorerGitPathChange    |             |
| CocExplorerGitMixed         | CocExplorerGitContentChange |             |
| CocExplorerGitModified      | CocExplorerGitContentChange |             |
| CocExplorerGitDeleted       |                             |             |
| CocExplorerGitIgnored       |                             |             |

### Bookmark

| Group name                    | Link to   | Description |
| ----------------------------- | --------- | ----------- |
| CocExplorerBookmarkRoot       | Constant  |             |
| CocExplorerBookmarkExpandIcon | Directory |             |
| CocExplorerBookmarkFilename   | String    |             |
| CocExplorerBookmarkFullpath   | Special   |             |
| CocExplorerBookmarkPosition   | Comment   |             |
| CocExplorerBookmarkLine       |           |             |
| CocExplorerBookmarkAnnotation | Comment   |             |

### Help

| Group name                 | Link to     | Description |
| -------------------------- | ----------- | ----------- |
| CocExplorerHelpLine        | Operator    |             |
| CocExplorerHelpHint        | Comment     |             |
| CocExplorerHelpTitle       | Boolean     |             |
| CocExplorerHelpSubTitle    | Label       |             |
| CocExplorerHelpMappingKey  | PreProc     |             |
| CocExplorerHelpAction      | Identifier  |             |
| CocExplorerHelpColumn      | Identifier  |             |
| CocExplorerHelpArg         | Identifier  |             |
| CocExplorerHelpDescription | Comment     |             |
| CocExplorerHelpConditional | Conditional |             |
