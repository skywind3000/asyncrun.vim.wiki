## Add additional runner

```VimL
function! s:my_runner(command)
    echo "run: " . a:command
endfunction

let g:asyncrun_runner = get(g:, 'asyncrun_runner', {})
let g:asyncrun_runner.test = { cmd -> s:my_runner(cmd) }
```

Than use:

```VimL
:AsyncRun -mode=term -pos=test ls -la $(VIM_FILEDIR)
```