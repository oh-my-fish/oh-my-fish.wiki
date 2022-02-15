## Pacman PKGBUILD

I just wrote the first version of PKGBUILD file for installing `oh-my-fish` in a proper(?) way. Please correct any mistakes you can find since I am not an expert in the matter and hope it can help you to try out this amazing utility for the `fish <><` shell.

## Installing from PKGBUILD

Simply save the PKGBUILD somewhere in a separate folder and install via `makepkg`:

```bash
makepkg -si
```

**Flags**:
- `s`: Install missing dependencies
- `i`: Install the package directly after building it

## Special thanks to the author

Thanks a lot to the author for providing useful CLI flags that simplified the PKGBUILD writing process a lot. Definitely a star for that.