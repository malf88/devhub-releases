# DevHub

Painel local dos repositórios Git do desenvolvedor: estado e diff de cada projeto, clone, `.env`, branches, status no Docker e assistentes de IA. Roda no seu computador, em <http://127.0.0.1:4747>.

Este repositório só distribui o instalador (Linux x86_64).

## Instalar ou atualizar

```sh
curl -LO https://github.com/malf88/devhub-releases/releases/latest/download/devhub-instalador.sh
sh devhub-instalador.sh
devhub
```

Instala em `~/.local/share/devhub`, com o comando `devhub` em `~/.local/bin` (se essa pasta não estiver no `PATH`, o instalador mostra o caminho completo). Atualizar mantém os dados, os projetos, os agentes criados pela tela e os que você editou.

Os projetos ficam em `~/.local/share/devhub/repositories`. Para usar outra pasta:

```sh
DEVHUB_PROJECTS_DIR="$HOME/dev" devhub
```

## Requisitos

- Linux x86_64 com glibc 2.35 ou mais nova (Ubuntu 22.04 ou posterior).
- `git` (2.41 ou mais novo para trocar de branch), `ssh` e `timeout`.
- Opcionais: `docker` e as CLIs de IA `claude`, `kiro-cli`, `agy`, `codex` e `dsh`.
- Para finalizar branch com o DeepSeek Harness (`dsh`): `bubblewrap`, em `/usr/bin/bwrap` (no Ubuntu e no Debian, `sudo apt install bubblewrap`).

## Atenção

O DevHub não tem login: qualquer programa ou usuário do computador que acesse a porta 4747 pode ler e alterar os `.env` dos projetos. As funções de IA executam as CLIs com o seu usuário.

## Desinstalar

Apaga o programa, os dados **e os projetos clonados dentro da pasta dele**:

```sh
rm -rf ~/.local/share/devhub ~/.local/bin/devhub
```
