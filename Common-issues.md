## Git is slow / themes are slow / `cd` is slow

Quite a few OMF themes show Git repository information in their prompts, which requires the theme to run one or more Git commands to query repo information. If this operation takes a long time, then the theme can also take a logn time to draw the prompt and overall the shell will feel very slow.

There are multiple reasons why this can happen: you have huge Git repos, running over a slow file system, or even [Windows-specific Git issues](#everything-is-broken-on-windows).

[See related issues](https://github.com/oh-my-fish/oh-my-fish/issues?utf8=%E2%9C%93&q=label%3Agit)

## Everything is broken on Windows

There are many different flavors of Git the can be installed in various ways on Windows that can cause Git itself to perform very badly or act in strange ways. Since OMF relies heavily on Git for most of its infrastructure, this can cause bugs, slowness, or even the inability to install OMF if Git is not set up correctly on Windows.

In general, we've improved the installer over the years to catch these kinds of problems with the shell environment and to point them out for you automatically so that you know what to look for. In general, here are a few guidelines:

- Use the Git command appropriate for the environment where Fish is installed. It is possible to accidentally use a version of Git compiled for a totally different kind of environment inside of another, where it will either perform badly or buggy.
    - When using Cygwin, use the `git` command installed using Cygwin.
    - When using Windows Subsystem for Linux (WSL), install and use the Git provided in the package repos for your Git install.
- Make sure commands like `sort` are POSIX-compatible, and not the DOS versions of the command with the same name.
- Never use `autocrlf`!

[See related issues](https://github.com/oh-my-fish/oh-my-fish/issues?utf8=%E2%9C%93&q=label%3Awindows)