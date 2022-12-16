# Installation
`jira-cli` is available as a downloadable binary for Linux, macOS, and Windows from the [releases page](https://github.com/ankitpokhrel/jira-cli/releases).

## Available Options

- [Docker](#docker)
- [Homebrew](#homebrew)
- [FreeBSD](#freebsd)
- [NetBSD](#netbsd)
- [Nix](#nix)
- [Scoop (Windows)](#scoop-windows)
- [Manual](#manual)

### Docker
You can use the available docker image to run `jira-cli` inside a docker container.

```sh
docker run -it --rm ghcr.io/ankitpokhrel/jira-cli:latest
```

### Homebrew

> Maintainer: [@ankitpokhrel](https://github.com/ankitpokhrel)

You can use Homebrew tap in macOS to install `jira-cli`.

```sh
brew tap ankitpokhrel/jira-cli
brew install jira-cli
```

### FreeBSD

> Maintainer: [@fraggerfox](https://github.com/fraggerfox)

You can install it from the ports tree using the following command

```sh
cd /usr/ports/www/jira-cli/ && make install clean
```

or directly from the binary package repository using the command

``` sh
pkg install jira-cli
```

### NetBSD

> Maintainer: [@fraggerfox](https://github.com/fraggerfox)

You can install it from pkgsrc using the following command

```sh
cd /usr/pkgsrc/www/jira-cli/ && make install clean
```

or directly from the binary package repository using the command

``` sh
pkgin install jira-cli
```

### Nix

> Maintainer: [@bryanasdev000](https://github.com/bryanasdev000) and [@anthonyroussel](https://github.com/anthonyroussel)

You can use Nix to run `jira-cli`.

```sh
nix-shell -p jira-cli-go
```

You can also use Nix to imperatively install `jira-cli`.

```sh
nix-env -f '<nixpkgs>' -iA jira-cli-go
```

Alternatively, you can install it the declarative way in NixOS with `environment.systemPackages`/`users.users.<name>.packages` or with Home Manager in any Linux distro with `home.packages`.

### Scoop (Windows)

You can use Scoop to install `jira-cli`. First, [Install Scoop via Powershell](https://scoop.sh/), then install `jira-cli:

```
scoop bucket add extras
scoop install jira-cli
```

### Manual
You can also install the runnable binary to your `$GOPATH/bin` (go1.16+).

```sh
go install github.com/ankitpokhrel/jira-cli/cmd/jira@latest
```