just use:

```VimL
:AsyncRun -program=make ...
```

This option will allow asyncrun reading the content of `&makeprg` and composite it with following command into a new one. And old ':make' command can be replaced with this option now.

