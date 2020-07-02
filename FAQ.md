## Use with Yggdroot/indentLine or nathanaelkane/vim-indent-guides

```vim
" for vim-indent-guides
let g:indent_guides_exclude_filetypes = ['coc-explorer']

" for indentLine
let g:indentLine_fileTypeExclude = ['coc-explorer']
```

## I wanna apply coc-explorer settings in .vimrc

Check out the `coc.nvim` help documentation, `:h coc#config()` or `:h g:coc_user_config`

## Why my file icon has not color?

Note: The `explorer.icon.enableVimDevicons` option is doesn't support color.

When you only turn on the `explorer.icon.enableNerdfont`, if there is still no color, you need to enable the 24-bit RGB color in vim.

The below command may help.
```sh
TERM="xterm-256color" vim -c 'set termguicolors | set background=dark'
```
