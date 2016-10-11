Add these few lines to your `.vimrc`:

```VimL
" open the quickfix window whenever something adds to it
augroup vimrc
    autocmd QuickFixCmdPost * botright copen 8
augroup END
```

