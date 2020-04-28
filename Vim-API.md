# Vim API

## Base types

### ExplorerFinder

Type：`'closest' | number >= 0`

Closest, or bufnr, or 0 for current buffer

### Position

Type: `'current' | number | ['relative', number, string?]`

- `'current'`: The current cursor line
- `number`: The absolute line index
- `['relative', number, string?]`: The relative line index
  - subparameter 2 `number`: The relative line index
  - subparameter 3 `string?`: Explorer source type

### Action

Type: `string | {'name': string, 'args': string[]}`

----

## API List

### explorer.doAction

Arguments:

| name           | type           | default     | description |
| -------------- | -------------- | ----------- | ----------- |
| explorerFinder | ExplorerFinder |             |             |
| actions        | Action[]       |             |             |
| positions      | Position[]     | ['current'] |             |
| actionMode     | 'n' \| 'v'     | 'n'         |             |
| count          | number         | 1           |             |

Examples:

```vim
:call CocAction('runCommand', 'explorer.doAction', 0, ['expandable?', 'expand', 'open'])
:call CocAction('runCommand', 'explorer.doAction', 0, ['nodeNext'], [5])
:call CocAction('runCommand', 'explorer.doAction', 'closest', ['reveal'], ['relative', 0, 'file'])
```

### explorer.getNodeInfo

Arguments:

| name           | type           | default   | description |
| -------------- | -------------- | --------- | ----------- |
| explorerFinder | ExplorerFinder |           |             |
| position       | Position       | 'current' |             |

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
v:null " when icon is not found
```

Examples:

```vim
:echo CocAction('runCommand', 'explorer.getIcon', 'path/to/main.c') " {"name":"c","code":"","color":"#519aba"}
:echo CocAction('runCommand', 'explorer.getIcon', 'path/to/package.json') " {"name":"json","code":"","color":"#cbcb41"}
:echo CocAction('runCommand', 'explorer.getIcon', 'path/to/node_modules', v:true) " {"name":"javascript","code":"","color":"#cbcb41"}
```
