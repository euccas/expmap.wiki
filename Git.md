# Git

## Git Config

### Set difftool

```
git difftool --help # show HTML help
git difftool --tool-help # show which tools you can set and use
git difftool --tool=bc # use Beyond Compare as difftool
```

### Config difftool

```
git config --global diff.tool bc
git config --global diff.prompt false
```
