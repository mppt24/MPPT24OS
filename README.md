<div lang="pt-PT">

# MPPT24OS

Projetos Linux para proteger uma rede doméstica, acompanhar a saúde de um servidor e experimentar aplicações de IA local.

## Explorar os projetos

### Publicado

- **Ver quatro demonstrações com dados fictícios.** Organização de um projeto, GitHub Desktop, Rust no Termux e leitura de um relatório CORE. [Abrir as demonstrações](docs/demonstracoes-publicas.md)

- **Ver o software do servidor doméstico.** O infográfico do ESCUDO pode ser visto diretamente nesta página. [Ver o MPPT24 ESCUDO](#mppt24-escudo)
- **Experimentar uma aplicação local.** O AGI Absoluta é um protótipo de chat com calculadora e conversor. O guia indica o que precisas, como abrir a página e o resultado a esperar. [Experimentar o AGI Absoluta](https://github.com/mppt24/mppt24-agi-absoluta#experimentar)
- **Perceber como se observa um sistema Linux.** O CORE tem código, documentação, testes e um instalador local validado. [Primeiros passos no CORE](https://github.com/mppt24/mppt24-core#primeiros-passos)

[Guias dos 16 repositórios públicos](GUIA.md#guias-dos-reposit%C3%B3rios-p%C3%BAblicos) · [Como ler registos e confirmar testes](GUIA.md#como-ler-os-registos)

### Em evolução

- MPPT24 CORE · Empacotamento e instalação automática em produção.
- [Configuração do servidor](https://github.com/mppt24/mppt24-server-setup) · Rotinas de configuração e atualização.
- [Rust no Termux](https://github.com/mppt24/rustlinux-termux-installer) · Verificação do ambiente e instalador.
- [MPPT24 Bootstrap](https://github.com/mppt24/mppt24-bootstrap) · Documentação e preparação do arranque dos componentes.

### Em avaliação

O [AI Hub](https://github.com/mppt24/ai-hub-publish#testar-a-api-localmente) é um protótipo. Podes confirmar que o serviço responde localmente. Para experimentar o chat é preciso ligar ao Ollama. As integrações externas do AGI Absoluta continuam em avaliação.

### Critério de publicação

Uma versão entra na lista de entregas publicadas quando está validada e a versão a disponibilizar está identificada. Um projeto com uma base validada pode ter trabalhos em evolução em paralelo. Os ensaios em avaliação só passam a entregas depois de validados. A manutenção destina-se às correções e atualizações de versões já publicadas.

## MPPT24 ESCUDO

O ESCUDO reúne proteção de rede, serviços privados, monitorização e cópias de segurança. A edição de **1 de dezembro de 2026** apresenta o inventário e o estado observado nessa data. Consulta os [exemplos de registos do ESCUDO](GUIA.md#como-ler-um-registo-do-escudo) para interpretar esses resultados.

![Infográfico do MPPT24 ESCUDO de 1 de dezembro de 2026. A lista de software, os resultados da monitorização e o estado dos restauros estão transcritos a seguir.](docs/mppt24-escudo-infografico-2026-12-01.webp)

[Ver infográfico em tamanho completo](docs/mppt24-escudo-infografico-2026-12-01.webp) · [Consultar inventário em texto](#software-do-escudo-em-texto)

### Software do ESCUDO em texto

**Ubuntu Server** é o sistema principal. **Arch Linux** aparece como ambiente Linux.

- **Rede e segurança.** AdGuard Home, Tailscale, WireGuard, OpenSSH, UFW, Fail2Ban, Suricata e AppArmor.
- **Web e dados.** Nextcloud, Samba, nginx, Apache, PHP-FPM, MySQL, Redis e Voa, a plataforma de vídeo livre.
- **Monitorização e diagnóstico.** Netdata, Prometheus, Grafana, Glances, Cockpit, TShark, tcpdump e escudo-painel, o painel de terminal de leitura.
- **Contentores, IA e aplicações.** Docker, LXD, Ollama, MPPT24IA, Mosquitto, SABnzbd, Wekan e Claude Code.
- **Rede e proteção.** Docker com configuração reforçada e Cockpit protegido pelo Fail2Ban.
- **Cópias, observação e tarefas automáticas.** rsync para cópias locais, Borg, MPPT24 CORE, systemd, cron e Escudo Check.

Em 1 de dezembro, a auditoria do conjunto monitorizado registou **0 unidades em falha, 11 serviços ativos, 5 inativos e 3 discos sem alertas SMART**. O CORE apresentou **7 observadores sem avisos nem erros**.

O Borg faz uma cópia cifrada diária para um segundo computador. O ESCUDO não consegue apagar essas cópias. O **restauro de teste foi confirmado a 30 de novembro**. O **restauro integral continua por validar**.

<details>
<summary>Inventário anterior de 21 de novembro de 2026</summary>

![Infográfico histórico do MPPT24 ESCUDO, inventário de 21 de novembro de 2026.](docs/mppt24-escudo-infografico.png)

Na edição anterior, a cópia de 15 de novembro estava concluída e o teste tinha restaurado três ficheiros.

</details>

## Materiais antigos neste repositório

As pastas antigas guardam apontamentos, cópias de apresentações e uma maquete. Se chegaste pelo separador **Code** e abriste uma dessas pastas, o guia indica o projeto atual correspondente. [Encontrar o projeto atual a partir de uma pasta antiga](GUIA.md#materiais-antigos)

## Contribuir

Para uma dúvida, sugestão ou erro público, abre um tópico no repositório do componente. Se a dúvida for sobre este índice, usa os [tópicos do MPPT24OS](https://github.com/mppt24/MPPT24OS/issues).

Num erro, indica o que tentaste fazer, o que esperavas e o que aconteceu. Acrescenta a versão e uma mensagem de exemplo quando isso ajudar a reproduzir. Para uma falha de segurança no CORE, usa o [canal indicado na política de segurança](https://github.com/mppt24/mppt24-core/blob/main/SECURITY.md).

## Licenças

O MPPT24OS usa [MIT](LICENSE). O MPPT24 CORE usa [AGPL-3.0](https://github.com/mppt24/mppt24-core/blob/main/LICENSE). Os módulos [Configuração do servidor](https://github.com/mppt24/mppt24-server-setup/blob/main/LICENSE) e [Rust no Termux](https://github.com/mppt24/rustlinux-termux-installer/blob/main/LICENSE) usam MIT. O AI Hub ainda não tem um ficheiro de licença publicado.

</div>
