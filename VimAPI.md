## Vim API

### explorer.action

Arguments:

| name       | type       | default |
| ---------- | ---------- | ------- |
| actions    | string[]   |         |
| actionMode | 'n' \| 'v' | 'n'     |
| count      | number     | 1       |

Examples:

```vim
:call CocAction('runCommand', 'explorer.action', ['expandable?', 'expand', 'open'])
:call CocAction('runCommand', 'explorer.action', ['nodeNext'], 'n', 5)
:call CocAction('runCommand', 'explorer.action', ['reveal'])
```

### explorer.getNodeInfo

Arguments:

| name      | type                                            | default   |
| --------- | ----------------------------------------------- | --------- |
| position  | 'current' \| 'root' \| 'relative' \| 'absolute' | 'current' |
| lineIndex | number \| null                                  | null      |

Examples:

```vim
:echo CocAction('runCommand', 'explorer.getNodeInfo')
:echo CocAction('runCommand', 'explorer.getNodeInfo', 'root')
:echo CocAction('runCommand', 'explorer.getNodeInfo', 'relative', 2)
:echo CocAction('runCommand', 'explorer.getNodeInfo', 'absolute', 5)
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
