# errormarker

[errormarker](https://github.com/mh21/errormarker.vim) is a plugin to highlights and sets error markers for lines with compile errors. It is very handy and has more than 5K downloads in [vim.org](http://www.vim.org/scripts/script.php?script_id=1861).

This plugin relys on an autocmd named `QuickFixCmdPost make` which will be triggered at the end of ':make' command.
And we can trigger that autocmd by setting "g:asyncrun_auto" to "make":

```VimL
let g:asyncrun_auto = "make"
```

This will execute an "doautocmd QuickFixCmdPost make" after background job finished and get `errormaker` to read ahd process the content of quickfix window:

![](https://raw.githubusercontent.com/skywind3000/asyncrun.vim/master/doc/errormarker.jpg)

Now when any AsyncRun command completes, `errormaker` will show the markers and ballons on the errors and warnings of source file. It's pretty cool. 

Here you may ask, "it is a very useful autocmd why doesn't asyncrun trigger it by default ?"
The reason is [here](https://github.com/skywind3000/asyncrun.vim/issues/18) if you are interested.

# fugitive

see [here](https://github.com/skywind3000/asyncrun.vim/wiki/Cooperate-with-vim-fugitive)

(this page is still editing in progress ...)