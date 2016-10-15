simply add few lines in your .vimrc to get cooperate with [vim-fugitive](https://github.com/tpope/vim-fugitive):

```VimL
command! -bang -nargs=* -complete=file Make AsyncRun -program=make <args>
```

Now 'Gpush` and `Gfetch` in vim-fugitive can be started with asyncrun. Because vim-fugitive is designed to 
compatible with the plugins who offer a ':Make' command in vim:

```VimL
    if exists(':Make') == 2
      noautocmd Make
    else
      silent noautocmd make!
      redraw!
      return 'call fugitive#cwindow()'
    endif
```


behave as a common asyncrun commands.

