## Add additional runner

```VimL
function! s:my_runner(opts)
    echo "run: " . a:opts.cmd
endfunction

let g:asyncrun_runner = get(g:, 'asyncrun_runner', {})
let g:asyncrun_runner.test = function('s:my_runner')
```

Than use:

```VimL
:AsyncRun -mode=term -pos=test ls -la $(VIM_FILEDIR)
```