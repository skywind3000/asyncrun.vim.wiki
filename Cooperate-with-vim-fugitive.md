simply add a few lines in your .vimrc to get cooperate with [vim-fugitive](https://github.com/tpope/vim-fugitive):

```VimL
command! -bang -nargs=* -complete=file Make AsyncRun -program=make @ <args>
```

The following '@' sign act like a separator to indicate following string is the make parameters. 

Now `Gpush` and `Gfetch` in vim-fugitive can be started with asyncrun. Because vim-fugitive is designed to 
compatible with the plugins who offered a ':Make' (like vim-dispatch and vim-build-tools-wrapper) in vim:

```VimL
    if exists(':Make') == 2
      noautocmd Make
    else
      silent noautocmd make!
      redraw!
      return 'call fugitive#cwindow()'
    endif
```

It is unwise to add a ':Make' command directly in asyncrun.vim, which may lead to conflict with other plugins.
After adding these lines, `Gpush` and `Gfetch` in vim-fugitive now can behave like a common asyncrun command:

![](https://raw.githubusercontent.com/skywind3000/asyncrun.vim/master/cooperate_with_fugitive.gif)

One more thing, don't forget to disable plugins like vim-dispatch and vim-build-tools-wrapper, which will override your `:Make` definition in your .vimrc to get it work.

