## Option Summary

- [g:asyncrun_exit](#gasyncrun_exit) - script will be executed after finished
- [g:asyncrun_bell](#gasyncrun_bell) - non-zero to ring a bell after finished
- [g:asyncrun_mode](#gasyncrun_mode) - 0:async(require vim 7.4.1829) 1:sync 2:shell
- [g:asyncrun_encs](#gasyncrun_encs) - set shell encoding if it's different from `&encoding`
- g:asyncrun_trim - non-zero to trim the empty lines in the quickfix window.
- g:asyncrun_auto - event name to trigger QuickFixCmdPre/QuickFixCmdPost, see [FAQ](https://github.com/skywind3000/asyncrun.vim/wiki/FAQ#can-asyncrunvim-trigger-an-autocommand-quickfixcmdpost-to-get-some-plugin-like-errormaker-processing-the-content-in-quickfix-)
- g:asyncrun_open - above zero to open quickfix window at given height after command starts
- g:asyncrun_timer - how many messages should be inserted into quickfix every 100ms interval.
- g:asyncrun_wrapper - enable to setup a command prefix.

## Option Details

### g:asyncrun_exit

define a script which will be executed after finished.

- type: `string`
- default: `''`

A text of vimscript to run when job finished. eg:

```VimL
let g:asyncrun_exit = "silent call system('afplay ~/.vim/notify.wav &')"
```

You can play a sound on Mac OS X when job finished like this.

### g:asyncrun_bell

- type: `integer`
- default: `0`

Ring the bell if set it to non-zero.

### g:asyncrun_mode

This option indicates how to start the job. 

- type: `integer`
- default: `0`

available modes:

- 0: start job asynchronously. 
- 1: start job with `make` system in vim.
- 2: start job by using `!` command.
- 3: start job in the background, no output to quickfix (+python or +python3 is required on windows).
- 4: start job in a new terminal window on windows.

Mode 0 will fall-back to 1 if you are using an old vim before version 8 or built without +job or +timers.

### g:asyncrun_encs

Job stdout/stderr encoding 

- type: `string`
- default: `''`

If your system's default encoding is different from vim's encoding, you can use this to tell vim what encoding are you using in the shell environment. for example, if Chinese / Japanese / Latin characters can't be display correctly in the quickfix window. see [encoding](https://github.com/skywind3000/asyncrun.vim/wiki/Quickfix-encoding-problem-when-using-Chinese-or-Japanese)