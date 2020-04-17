## Vim API

### explorer.doAction

Arguments:

| name       | type                                                                | default   | description                    |
| ---------- | ------------------------------------------------------------------- | --------- | ------------------------------ |
| bufnr      | >= 0                                                                | 0         | Bufnr, or 0 for current buffer |
| position   | 'current' \| 'root' \| ['relative', number] \| ['absolute', number] | 'current' | Bufnr, or 0 for current buffer |
| actions    | string[]                                                            |           |                                |
| actionMode | 'n' \| 'v'                                                          | 'n'       |                                |
| count      | number                                                              | 1         |                                |

Examples:

```vim
:call CocAction('runCommand', 'explorer.doAction', 0, 'current', ['expandable?', 'expand', 'open'])
:call CocAction('runCommand', 'explorer.doAction', 0, 'current', ['nodeNext'], 'n', 5)
:call CocAction('runCommand', 'explorer.doAction', 0, 'current', ['reveal'])
```

### explorer.getNodeInfo

Arguments:

| name     | type                                                                | default   | description                    |
| -------- | ------------------------------------------------------------------- | --------- | ------------------------------ |
| bufnr    | >= 0                                                                | 0         | Bufnr, or 0 for current buffer |
| position | 'current' \| 'root' \| ['relative', number] \| ['absolute', number] | 'current' | Bufnr, or 0 for current buffer |

Examples:

```vim
:echo CocAction('runCommand', 'explorer.getNodeInfo', 0)
:echo CocAction('runCommand', 'explorer.getNodeInfo', 0, 'root')
:echo CocAction('runCommand', 'explorer.getNodeInfo', 0, ['relative', 2])
:echo CocAction('runCommand', 'explorer.getNodeInfo', 0, ['absolute', 5])
```

### explorer.getIcon

Arguments:

| name        | type    | default |
| ----------- | ------- | ------- |
| filepath    | string  |         |
| isDirectory | boolean | false   |

Return:

```vim
{
  'name': string,
  'code': string,
  'color': string,
}

" or
v:null " when icon not found
```

Examples:

```vim
:echo CocAction('runCommand', 'explorer.getIcon', 'path/to/main.c') " {"name":"c","code":"","color":"#519aba"}
:echo CocAction('runCommand', 'explorer.getIcon', 'path/to/package.json') " {"name":"json","code":"","color":"#cbcb41"}
:echo CocAction('runCommand', 'explorer.getIcon', 'path/to/node_modules', v:true) " {"name":"javascript","code":"","color":"#cbcb41"}
```
