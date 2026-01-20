## Getting started
```bash
cd & git clone https://github.com/loicndjoyi/dotfiles
```

## Shell

*Note:* Starting with Catalina, OSX will use Zsh as its default shell, which you should strongly consider adopting. The following bash-based setup is discouraged.

### Utilities - Core Stack

Use [brew](https://brew.sh/):

```bash
brew install \
  hub \
  mise \
  yarn \
  tmux \
  overmind \
  redis
```

* [hub](https://github.com/github/hub) for interacting with the GitHub API
* [mise](https://mise.jdx.dev/) for managing programming language versions
* [yarn](https://yarnpkg.com/) for managing JavaScript packages
* [overmind](https://github.com/DarthSim/overmind) for managing Procfile-based applications
* [tmux](https://tmux.github.io/) for saving project state and switching between projects
* [redis](http://redis.io/) for storing key-value data

### Utilities - Ruby on Rails Stack (Optional)

If you're working with Ruby on Rails projects, add:

```bash
brew install \
  ruby-install \
  chruby
```

* [ruby-install](https://github.com/ruby/ruby-install) for installing Ruby
* [chruby](https://github.com/postmodern/chruby) for switching Ruby versions

## Apps



### Development


```bash
brew install --cask github dash iterm2 ngrok bruno visual-studio-code
```

* [Github Desktop](https://desktop.github.com/)
* [Dash](https://kapeli.com/dash)
* [iterm2](https://www.iterm2.com/)
* [ngrok](https://ngrok.com/)
* [Bruno](https://www.usebruno.com/) API testing tool

### Database

* [Postgres.app](https://postgresapp.com/) PostgreSQL database
* [Postico](https://eggerapps.at/postico/) PostgreSQL GUI
* [Base](https://menial.co.uk/base/) SQLite3 GUI


```bash
brew install --cask postico base
# For Postgres, use Postgres.app from https://postgresapp.com/
```

### Other


```bash
brew install --cask appcleaner bitwarden google-chrome sketch slack rectangle the-unarchiver wpsoffice
```

### Docker

Install docker:

```bash
brew install --cask docker
```

### Everything else

- `.bash_profile`
- `.git_config`
- `.global_ignore`

Create symlinks to your dotfiles in `~`. This will overwrite `~/.bash_profile` created by bash-it.

```bash
cd ~/dotfiles
rake install
```


## macOS Tips

- For system tweaks, see [macOS Defaults](https://github.com/mathiasbynens/dotfiles/blob/main/.macos) or maintain your own `osx/set-defaults.sh` if needed.
- For security, follow up-to-date macOS security guides (the [drduh guide](https://github.com/drduh/macOS-Security-and-Privacy-Guide) is still a good resource).

