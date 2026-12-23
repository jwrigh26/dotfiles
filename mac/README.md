# Mac setup

Shell, Vim and tmux settings for a new Mac, plus a getting started link for each tool they use.

## 1. Install Homebrew and the tools

Install [Homebrew](https://brew.sh/) first, and run the "Next steps" commands it prints at the end. Then:

```sh
brew install git vim tmux nvm uv colima docker docker-compose
brew install --cask tailscale-app
brew install --cask dotnet-sdk   # only if you write .NET code
```

## 2. Link the config files

This assumes the repo is at `~/dotfiles`. Any existing file is kept as `<name>.before-dotfiles`.

```sh
for f in zshrc vimrc tmux.conf; do
  if [ -e ~/.$f ] && [ ! -L ~/.$f ]; then mv ~/.$f ~/.$f.before-dotfiles; fi
  ln -sfn ~/dotfiles/mac/$f ~/.$f
done
```

Create the project folders that the shell shortcuts expect:

```sh
mkdir -p ~/workspace/{work,personal,experiments}
```

Then open a new terminal window to load the new settings.

## 3. Set up each tool

Work down the list and skip anything you don't need. Run the first command to check or set up the tool, then use the link to learn it.

| Tool | What it's for | First command | Getting started |
| --- | --- | --- | --- |
| Homebrew | Installs everything else | `brew doctor` | [Homebrew docs](https://docs.brew.sh/README), [Brewfiles](https://docs.brew.sh/Brew-Bundle-and-Brewfile) |
| zsh | The Mac's default shell | `echo $SHELL` | [Moving to zsh](https://scriptingosx.com/moving-to-zsh/) |
| Git | Version control | `git config --global user.name "Your Name"` | [Set up Git](https://docs.github.com/en/get-started/git-basics/set-up-git) |
| SSH key | Signs you in to GitHub | `ssh-keygen -t ed25519` | [Create a key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent), [add it to GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) |
| Vim | Text editor | `vimtutor` | [Interactive guide](https://digitalocean.com/community/tutorials/getting-started-with-vim-an-interactive-guide) (older, but the basics still apply) |
| tmux | Several terminals in one window | `tmux new -s main` | [tmux: Getting Started](https://github.com/tmux/tmux/wiki/Getting-Started) |
| nvm | Node.js versions | `nvm install --lts` | [nvm README](https://github.com/nvm-sh/nvm) |
| uv | Python versions, packages and tools | `uv python install 3.13` | [uv guides](https://docs.astral.sh/uv/guides/) |
| Spec Kit | Spec-driven development with AI agents | `uv tool install specify-cli` | [Spec Kit with Claude Code](#spec-kit-with-claude-code) |
| Colima | Runs Docker without Docker Desktop | `colima start` | [Colima README](https://github.com/abiosoft/colima) |
| Docker | Containers | `docker run --rm hello-world` | [Docker workshop](https://docs.docker.com/get-started/workshop/), [Compose quickstart](https://docs.docker.com/compose/gettingstarted/) |
| Tailscale | Private network between your devices | Open the app and sign in | [Install on macOS](https://tailscale.com/docs/install/mac) |
| .NET | C# and F# development | `dotnet --version` | [Hello World in 5 minutes](https://dotnet.microsoft.com/en-us/learn/dotnet/hello-world-tutorial/intro) |

## 4. Start databases in Docker

Optional. Run `colima start` first, then create only the ones you need. These are for local development, and they accept connections only from this Mac.

| Database | Create it once | Open a shell | Getting started |
| --- | --- | --- | --- |
| MongoDB | `docker run -d --name mongo8 -p 127.0.0.1:27017:27017 -v mongo8-data:/data/db mongo:8` | `db` | [Tutorial](https://www.mongodb.com/docs/manual/tutorial/getting-started/), [image](https://hub.docker.com/_/mongo) |
| Postgres | `docker run -d --name postgres -e POSTGRES_PASSWORD=dev -p 127.0.0.1:5432:5432 -v postgres-data:/var/lib/postgresql postgres:18` | `pg` | [Tutorial](https://www.postgresql.org/docs/current/tutorial.html), [image](https://hub.docker.com/_/postgres) |
| Redis | `docker run -d --name redis -p 127.0.0.1:6379:6379 -v redis-data:/data redis` | `rds` | [Quick start](https://redis.io/docs/latest/develop/get-started/data-store/), [image](https://hub.docker.com/_/redis) |

The `-v` part keeps the data in a Docker volume, so it survives removing the container.

## Colima day to day

Colima runs the small Linux VM that Docker needs on a Mac. These examples use `mongo8`, but `postgres` and `redis` work the same way.

| I want to | Run |
| --- | --- |
| Start for the day | `colima start`, then `docker start mongo8` |
| See if Colima is running | `colima status` |
| See all containers, including stopped ones | `docker ps -a` |
| See why a container stopped | `docker logs mongo8` |
| Stop for the day | `docker stop mongo8`, then `colima stop` |
| Start Colima whenever I log in | `brew services start colima` |
| Give Colima more power | `colima stop`, then `colima start --cpu 4 --memory 8` |

Database apps such as Studio 3T connect to `localhost:27017`.

### If something goes wrong

**"Port is already allocated."** Check `docker ps` first, because another container may be using the port. If none is, see which program has it:

```sh
lsof -nP -iTCP:27017 -sTCP:LISTEN
```

Quit that program the normal way. If it's `ssh` or `limactl`, it probably belongs to Colima, so run `colima stop` and `colima start` instead of killing it.

**Colima is stuck starting or stopping.** Force it to stop, then start it again:

```sh
colima stop --force
colima start
```

If that doesn't help, reset the VM. Colima 0.9 and later keeps your containers' data when you do this. Check with `colima version` first, and back up anything you can't lose.

```sh
colima delete
colima start
```

Don't add `--data` to `colima delete` unless you want to erase every container and database.

**"command not found: docker."** Relink it, then open a new terminal window:

```sh
brew link --overwrite docker
```

The [Colima FAQ](https://github.com/abiosoft/colima/blob/main/docs/FAQ.md) covers more problems.

## Spec Kit with Claude Code

The official quickstart uses GitHub Copilot in its examples. With Claude Code, only the setup command is different.

You need [Claude Code](https://www.anthropic.com/claude-code) installed first. Then, in your terminal, install Spec Kit and create a project:

```sh
uv tool install specify-cli
cd ~/workspace/personal
specify init my-project --integration claude
cd my-project
claude
```

To add Spec Kit to a project you already have, commit your work first, because this can replace files that have the same names as Spec Kit's. Then run this from the project's main folder:

```sh
specify init --here --force --integration claude
```

Type the next steps in Claude's chat, not in the terminal. Run them one at a time and review each result before you go on:

| Step | What it does |
| --- | --- |
| `/speckit-constitution` | Sets the project's ground rules. Run it once per project. |
| `/speckit-specify` | Describes what to build and why |
| `/speckit-plan` | Chooses the tech stack and design |
| `/speckit-tasks` | Breaks the plan into tasks |
| `/speckit-implement` | Builds it |
| `/speckit-converge` | Finds anything still missing. If it adds tasks, run `/speckit-implement` again. |

Add your own words after the first three, for example `/speckit-specify Build a photo organizer with albums grouped by date`.

Learn more:

- [Claude Code setup](https://github.github.io/spec-kit/integrations/claude.html)
- [Quickstart](https://github.github.io/spec-kit/quickstart.html): the steps work the same in Claude Code. Use `--integration claude` where it says `--integration copilot`.
- [Adding Spec Kit to an existing project](https://github.github.io/spec-kit/how-to/existing-projects.html)

## Shortcuts in these configs

**Vim**

| Keys | Action |
| --- | --- |
| `jk` | Leave insert mode |
| `Space w`, `Space q` | Save, quit |
| `Space h` | Clear search highlights |
| `y`, `p` | Copy to and paste from the Mac clipboard |

**tmux** (the prefix is `Ctrl+b`; the session name turns yellow while tmux waits for the next key)

| Keys | Action |
| --- | --- |
| prefix `\|`, prefix `-` | Split side by side, split top and bottom |
| prefix `h` `j` `k` `l` | Move between panes |
| prefix `[`, then `v`, `y` | Scroll back, select, copy to the Mac clipboard |
| prefix `r` | Reload the config |
| `Ctrl+Shift+Left`, `Ctrl+Shift+Right` | Move the current window |

**Shell**

| Command | Action |
| --- | --- |
| `cdev`, `cwork`, `cper`, `cexp` | Go to `~/workspace`, or its `work`, `personal` or `experiments` folder |
| `db`, `pg`, `rds` | Open a MongoDB, Postgres or Redis shell |

## Keep secrets out

This repo is public. Don't commit passwords, tokens, SSH keys or `.npmrc` login tokens.
