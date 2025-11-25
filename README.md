## Neovim For ThinkPad P1 Series Running Ubuntu Linux

On a fresh Ubuntu install, Mason’s Python-based tools (black, isort, ruff-lsp, etc.) may fail to install with errors like:

> The virtual environment was not created successfully because ensurepip is not available. On Debian/Ubuntu systems, you need to install the python3.12-venv package using the following command: `apt install python3.12-venv`.[10]

### 1. Install Python venv support

```bash
sudo apt update
sudo apt install python3.12-venv python3-venv
```

This installs the `venv` module that Mason uses to create virtual environments for its Python tools.[10]

### 2. Clean broken Mason environments (optional)

If Mason tried and failed to install tools before `venv` was available, remove the broken virtualenvs:

```bash
rm -rf ~/.local/share/nvim/mason/packages/beautysh/venv
rm -rf ~/.local/share/nvim/mason/packages/black/venv
rm -rf ~/.local/share/nvim/mason/packages/isort/venv
rm -rf ~/.local/share/nvim/mason/packages/ruff-lsp/venv
rm -rf ~/.local/share/nvim/mason/packages/pylint/venv
rm -rf ~/.local/share/nvim/mason/packages/mypy/venv
rm -rf ~/.local/share/nvim/mason/packages/debugpy/venv
```

Paths may differ slightly depending on which Mason packages are installed; this assumes the default Neovim data directory and Mason package layout.[10]

### 3. Reinstall tools via Mason

Open Neovim and:

```vim
:Mason
```

Then, in the Mason UI:

- For each Python-based package that previously failed (e.g. `black`, `isort`, `ruff-lsp`, `debugpy`, `mypy`, `pylint`), choose **Uninstall** and then **Install** again so they recreate their virtual environments with `venv` available.[10]

After this, Mason’s Python tools should install and run correctly on Ubuntu.

[1](https://dev.to/ralphsebastian/masonnvim-the-ultimate-guide-to-managing-your-neovim-tooling-4520)
[2](https://www.reddit.com/r/neovim/comments/10iopmo/how_to_setup_python_debugging_environment_with/)
[3](https://www.youtube.com/watch?v=4BnVeOUeZxc)
[4](https://github.com/mason-org/mason.nvim)
[5](https://blog.claude.nl/posts/setup-neovim-as-python-ide-with-virtualenvs/)
[6](https://www.siddharta.me/configuring-neovim-as-a-python-ide-2023.html)
[7](https://dev.to/tylerlwsmith/using-a-venv-with-neovims-python-lsp-4hpl)
[8](https://stackoverflow.com/questions/65847159/how-to-set-python-interpreter-in-neovim-for-python-language-server-depending-on)
[9](https://www.youtube.com/watch?v=jWZ_JeLgDxU)
[10](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/109873288/7d16ee64-ef05-432b-a73f-ca8017a84d58/paste.txt)
