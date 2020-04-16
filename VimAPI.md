## Vim API

### explorer.doAction

Arguments:

| name       | type       | default | description                    |
| ---------- | ---------- | ------- | ------------------------------ |
| bufnr      | >= 0       | 0       | Bufnr, or 0 for current buffer |
| actions    | string[]   |         |                                |
| actionMode | 'n' \| 'v' | 'n'     |                                |
| count      | number     | 1       |                                |

Examples:

```vim
:call CocAction('runCommand', 'explorer.doAction', 0, ['expandable?', 'expand', 'open'])
:call CocAction('runCommand', 'explorer.doAction', 0, ['nodeNext'], 'n', 5)
:call CocAction('runCommand', 'explorer.doAction', 0, ['reveal'])
```

### explorer.getNodeInfo

Arguments:

| name      | type                                            | default   | description                    |
| --------- | ----------------------------------------------- | --------- | ------------------------------ |
| bufnr     | >= 0                                            | 0         | Bufnr, or 0 for current buffer |
| position  | 'current' \| 'root' \| 'relative' \| 'absolute' | 'current' |                                |
| lineIndex | number \| null                                  | null      |                                |

Examples:

```vim
:echo CocAction('runCommand', 0, 'explorer.getNodeInfo')
:echo CocAction('runCommand', 0, 'explorer.getNodeInfo', 'root')
:echo CocAction('runCommand', 0, 'explorer.getNodeInfo', 'relative', 2)
:echo CocAction('runCommand', 0, 'explorer.getNodeInfo', 'absolute', 5)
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
