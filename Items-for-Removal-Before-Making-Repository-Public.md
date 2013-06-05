Should this safecast api repository be open sourced, several files should be removed that contain public keys and other information that cannot be released to the public.

GitHub provides an excellent [FAQ on using `git filter-branch`](https://help.github.com/articles/remove-sensitive-data).  

***Please note that all passwords should be changed when making this repository public even though this repository is currently private, GitHub URLs for specific files at specific hashes may be cached and publicized during the transition***

## Security Risks

```
doc/ssl/*
doc/.pgpass