# errormarker

[errormarker](https://github.com/mh21/errormarker.vim) is a plugin to highlights and sets error markers for lines with compile errors. It is very handy and has more than 5K downloads in [vim.org](http://www.vim.org/scripts/script.php?script_id=1861).

This plugin relys on an autocmd named `QuickFixCmdPost make` which will be triggered at the end of ':make' command.
And we can trigger that autocmd by setting "g:asyncrun_auto" to "make":

```VimL
let g:asyncrun_auto = "make"
```

This will execute an "doautocmd QuickFixCmdPre make" before executing and "doautocmd QuickFixCmdPost make" after job finished, which will get `errormaker` to read and process the content of quickfix window:

![](https://raw.githubusercontent.com/skywind3000/asyncrun.vim/master/doc/errormarker.jpg)

Now when any AsyncRun command completes, `errormaker` will show the markers and ballons on the errors and warnings of source file. It's pretty cool. 

Here you may ask, "it is a very useful autocmd why doesn't asyncrun trigger it by default ?"

Because many people may set a quickfixpost command to translate encoding in quickfix window like below, which will cause a strange experience with asyncrun:

```VimL
	function QfMakeConv()
	   let qflist = getqflist()
	   for i in qflist
	      let i.text = iconv(i.text, "cp936", "utf-8")
	   endfor
	   call setqflist(qflist)
	endfunction

	au QuickfixCmdPost make call QfMakeConv()
```

This piece of code is from `:h QuickFixCmdPost-example`, many non-english-speaking people use it. `setqflist` will cause the cursor of quickfix window rewind to the first line, it's innocuity in the old days, but very ugly with async jobs.

There is also a local autocmd option `-auto=?` if you want to trigger the autocmd just for the current command:

```VimL
:AsyncRun -auto=make gcc %
```

So, both "g:asyncrun_auto" and "-auto=?" can get errormaker to work.

# fugitive

see [here](https://github.com/skywind3000/asyncrun.vim/wiki/Cooperate-with-vim-fugitive)

(this page is still been editing in progress ...)