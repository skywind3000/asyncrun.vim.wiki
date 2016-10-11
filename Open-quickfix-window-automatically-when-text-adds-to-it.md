Add these few lines to your `.vimrc`:

```VimL
augroup vimrc
    autocmd QuickFixCmdPost * botright copen 8
augroup END
```

And the quickfix window will be open when something adds to it.

