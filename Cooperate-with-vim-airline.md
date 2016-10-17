Using `vim-airline` to indicate command status(`running`, `success` or `failure`) in `asyncrun`: 

Add these lines to your .vimrc:

```VimL
let g:airline_section_error = airline#section#create_right(['%{g:asyncrun_status}'])
```

