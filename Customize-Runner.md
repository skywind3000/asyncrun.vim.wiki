AsyncRun allows you to define new runners to specify how to run your command. It can be useful when you want your commands run in a tmux split, a new gnome-terminal window, or a [floaterm](https://github.com/voldikss/vim-floaterm) window. 

## Basic Way

A runner is a function with one argument `opts` as a dictionary, from which stores the command string, working directory and other parameters passed with `:AsyncRun` command. All the runners must be recorded in a global dictionary `g:asyncrun_runner`, so that AsyncRun can recognize them.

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

When `-mode=term` and `-pos=test` are provided, runner `test` will be called. In this example, runner function `s:my_runner` does nothing but display the command in the bottom of your vim. 

## Tmux Pane

It is very easy to make the command run in a tmux pane with [vimux](https://github.com/benmills/vimux):

```VimL
function! s:run_tmux(opts)
    " asyncrun has temporarily changed dir for you
    " getcwd() in the runner function is the target directory defined in `-cwd=xxx`  
    let cwd = getcwd()   
    call VimuxRunCommand('cd ' . shellescape(cwd) . '; ' . a:opts.cmd)
endfunction

let g:asyncrun_runner = get(g:, 'asyncrun_runner', {})
let g:asyncrun_runner.tmux = function('s:run_tmux')
```

And you are able to use:

```VimL
:AsyncRun -mode=term -pos=tmux ls -la
```

screenshot:

![](https://github.com/skywind3000/images/raw/master/p/asyncrun_extra/p_tmux.gif)

You can specify pane position (vertical or horizontal) and size, just check vimux's doc.

## Gnome-terminal

code:

```VimL
function! s:run_gnome(opts)
    let cmds = []
    let cmds += ['cd ' . shellescape(getcwd()) ]
    let cmds += [a:opts.cmd]
    let cmds += ['read -n1 -rsp "press any key to continue ..."']
    let text = shellescape(join(cmds, ";"))
    let command = 'gnome-terminal -- bash -c ' . text
    call system(command . ' &')
endfunction

let g:asyncrun_runner = get(g:, 'asyncrun_runner', {})
let g:asyncrun_runner.gnome = function('s:run_gnome')
```

command:

```
:AsyncRun -mode=term -pos=gnome  ls -la
```

screenshot:

![](https://github.com/skywind3000/images/raw/master/p/asyncrun_extra/p_gnome_gvim.gif)

## Gnome-terminal Tab

code:

```VimL
function! s:run_gnome_tab(opts)
    let cmds = []
    let cmds += ['cd ' . shellescape(getcwd()) ]
    let cmds += [a:opts.cmd]
    let cmds += ['read -n1 -rsp "press any key to continue ..."']
    let text = shellescape(join(cmds, ";"))
    let command = 'gnome-terminal --tab --active -- bash -c ' . text
    call system(command . ' &')
endfunction

let g:asyncrun_runner = get(g:, 'asyncrun_runner', {})
let g:asyncrun_runner.gnome_tab = function('s:run_gnome_tab')
```

command:

```VimL
:AsyncRun -mode=term -pos=gnome_tab  ls -la
```

screenshot:

![](https://github.com/skywind3000/images/raw/master/p/asyncrun_extra/p_gnome_tab.gif)