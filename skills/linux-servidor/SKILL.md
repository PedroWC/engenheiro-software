---
name: linux-servidor
description: Use ao administrar ou diagnosticar um servidor Linux (processos, serviços systemd, permissões, usuários, disco, rede, SSH, logs), ao endurecer (hardening) uma máquina nova ou ao escrever um shell script de operação. Baseado em Começando com o Linux e Guia prático do servidor Linux (Casa do Código).
---

# Linux para servidores

A maior parte do software roda em Linux, mesmo quando está num contêiner ou numa função serverless. Saber ler processos, permissões, disco, rede e logs é o que separa um diagnóstico de cinco minutos de uma tarde de tentativa e erro. Esta skill resume o essencial dos livros e indica como investigar sem piorar a situação.

## Quando usar

- Aplicação caiu, ficou lenta ou não sobe num servidor.
- Configurar uma VM nova (usuários, SSH, firewall, serviço da aplicação).
- Escrever um script de operação ou de deploy.
- Revisar permissões e endurecimento de uma máquina.

## Regras de operação

1. **Investigue antes de mudar**: leia logs e estado; anote o que encontrou. Só então altere, uma coisa por vez.
2. **Nada configurado à mão em produção** sem virar código depois (Ansible, cloud-init, imagem). O que é feito à mão some na próxima máquina (veja `ci-cd`).
3. **Menor privilégio**: a aplicação roda com usuário próprio, sem shell e sem `sudo`.
4. **Comandos destrutivos** (`rm -rf`, `dd`, `mkfs`, `chmod -R`, `iptables -F`) só com o caminho conferido e com quem é dono do servidor de acordo.

## Roteiro de diagnóstico

| Pergunta | Comandos | Livro |
|---|---|---|
| O processo está vivo? | `systemctl status app`, `ps aux \| grep app`, `pgrep -a node` | Começando, cap. 9 |
| O que ele disse? | `journalctl -u app -n 200 --no-pager`, `journalctl -u app -f`, `/var/log/` | Guia, cap. 4 |
| CPU e memória? | `top`/`htop`, `free -h`, `vmstat 1`, `dmesg -T \| grep -i oom` | Começando, cap. 9 |
| Disco cheio? | `df -h`, `df -i` (inodes), `du -sh /var/* \| sort -h` | Guia, cap. 11 e 12 |
| Porta aberta? | `ss -tlnp`, `curl -v localhost:3000/health` | Guia, cap. 8 |
| Rede e DNS? | `ip a`, `ip r`, `dig nome`, `ping`, `traceroute`, `nc -vz host 1521` | Guia, cap. 8 |
| Permissão? | `ls -l`, `id usuario`, `namei -l /caminho/arquivo` | Começando, cap. 6 |

## Serviço da aplicação com systemd

```ini
# /etc/systemd/system/app.service
[Unit]
Description=API de pedidos
After=network-online.target

[Service]
User=app
Group=app
WorkingDirectory=/opt/app
EnvironmentFile=/etc/app/app.env      # permissão 600, dono root:app
ExecStart=/usr/local/bin/bun dist/main.js
Restart=on-failure
RestartSec=5
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/var/lib/app

[Install]
WantedBy=multi-user.target
```

Depois: `systemctl daemon-reload && systemctl enable --now app`. Logs vão para o journal; não reinvente arquivos de log com rotação manual.

## Permissões e usuários (Começando, cap. 5 e 6; Guia, cap. 5)

- Leia `rwx` por dono, grupo e outros. Diretório precisa de `x` para ser atravessado.
- Arquivo de configuração com segredo: `chmod 600` e dono correto. Nunca `777` para "resolver".
- Siga a hierarquia de diretórios (FHS): binários em `/usr/local/bin` ou `/opt/app`, configuração em `/etc/app`, dados em `/var/lib/app`, logs no journal ou em `/var/log/app`.

## Hardening mínimo (Guia, cap. 10 e 14)

- SSH só com chave, `PermitRootLogin no`, `PasswordAuthentication no`; considere porta e `AllowUsers`.
- Firewall (`ufw`, `firewalld` ou security group da nuvem) liberando apenas as portas necessárias.
- Atualizações de segurança automáticas (`unattended-upgrades` ou equivalente).
- Remova pacotes e serviços que não usa; menos superfície, menos risco.
- Sincronização de horário (`chrony`/`systemd-timesyncd`): certificados e logs dependem disso.

## Shell script de operação (Começando, cap. 10; Guia, cap. 7)

```bash
#!/usr/bin/env bash
set -euo pipefail          # falha no primeiro erro, em variável indefinida e em pipe
IFS=$'\n\t'

readonly APP_DIR="/opt/app"
log() { printf '%s %s\n' "$(date -Is)" "$*" >&2; }

main() {
  [[ -d "$APP_DIR" ]] || { log "diretório $APP_DIR não existe"; exit 1; }
  log "reiniciando serviço"
  systemctl restart app
}
main "$@"
```

Sempre entre aspas nas variáveis, valide argumentos e rode `shellcheck`. Script que cresce além de algumas dezenas de linhas ou precisa de lógica vira um programa em TypeScript (veja `typescript-node`).

## Checklist

- [ ] Aplicação roda como serviço systemd, com usuário próprio e restart
- [ ] Segredos em arquivo `600` ou no cofre, nunca no unit file nem no histórico do shell
- [ ] SSH sem senha e sem root; firewall restrito
- [ ] Atualizações de segurança automáticas
- [ ] Disco e inodes monitorados, com alerta antes de encher
- [ ] Configuração da máquina reproduzível por código
- [ ] Scripts com `set -euo pipefail` e passando no `shellcheck`

## Fontes

Resumos e paráfrases; consulte os livros para os exemplos completos. As obras têm direitos autorais e não devem ser copiadas.

- *Começando com o Linux: Comandos, serviços e administração* (Casa do Código). Cap. 2 (shell), 3 (arquivos), 5 (estrutura de diretórios), 6 (usuários), 7 (pacotes), 9 (processos), 10 (shell script).
- *Guia prático do servidor Linux: Administração Linux para iniciantes* (Casa do Código). Cap. 4 (comandos), 5 (FHS), 7 (shell script), 8 (redes), 9 (programas), 10 (SSH), 11 e 12 (disco e quotas), 14 (hardening), 17 (LVM), 19 e 20 (Apache e proxy).
- *Caixa de Ferramentas DevOps*, cap. 1 (Linux, SSH e Git).

Skills relacionadas: `containers`, `ci-cd`, `aws-seguranca`.
