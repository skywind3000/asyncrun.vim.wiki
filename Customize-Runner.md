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

## Run command in tmux pane

When we want to run command in a tmux pane, we can use [vimux](https://github.com/benmills/vimux) for this:

```VimL
function! s:run_tmux(opts)
    " asyncrun has temporarily changed dir for you
    " getcwd() in the runner function is your target directory defined in `-cwd=xxx`  
    let cwd = getcwd()   
    call VimuxRunCommand('cd ' . shellescape(cwd) . '; ' . a:opts.cmd)
endfunc

let g:asyncrun_runner = get(g:, 'asyncrun_runner', {})
let g:asyncrun_runner.tmux = function('s:run_tmux')
```

And you are able to use:

```VimL
:AsyncRun -mode=term -pos=tmux ls -la
```

