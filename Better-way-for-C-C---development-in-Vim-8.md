I mainly use vim to write C/C++ codes, and the plugin [AsyncRun](https://github.com/skywind3000/asyncrun.vim) is originated for C/C++ development. Here is a quick glance for speeding up your work flow:

## Quick setup

```VimL
Plug 'skywind3000/asyncrun.vim'

" automatically open quickfix window when AsyncRun command is executed
" set the quickfix window 6 lines height.
let g:asyncrun_open = 6

" ring the bell to notify you job finished
let g:asyncrun_bell = 1

" F10 to toggle quickfix window
nnoremap <F10> :call asyncrun#quickfix_toggle(6)<cr>
```

When you input `:AsyncRun echo hello` in the command line:

![](https://github.com/skywind3000/asyncrun.vim/raw/master/doc/simple.png)

You will see the realtime command output in the open quickfix window.

