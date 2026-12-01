<div lang="pt-PT">

# Guia de MPPT24OS

[Arquivo visual com legendas](docs/arquivo-visual.md) · [Demonstrações com dados fictícios](docs/demonstracoes-publicas.md)

**Estado:** Portal público.

Índice dos projetos e apresentação do ESCUDO.

[Ver os 20 itens do catálogo](#guias-dos-reposit%C3%B3rios-p%C3%BAblicos) · [Ler o exemplo do ESCUDO em texto](README.md#software-do-escudo-em-texto)

## Onde começar

Escolhe no [catálogo de projetos](#guias-dos-reposit%C3%B3rios-p%C3%BAblicos) ou abre os [exemplos de registos do ESCUDO](#como-ler-um-registo-do-escudo). Para ver como funciona a monitorização e o restauro, abre o [exemplo ilustrado do ESCUDO](README.md#mppt24-escudo).

## Como confirmar

O GitHub regista cada execução dos testes em **Actions**. Abre a execução «Verificar documentação», confirma a data e a versão junto de *Commit*, e abre a etapa que queres ver. Nas execuções concluídas, *Success* indica que todas as etapas obrigatórias passaram. [Ver um ensaio concluído](https://github.com/mppt24/MPPT24OS/actions/runs/44920015000)

## Como ler os registos

Em **Actions**, a tarefa «Cópia temporária e restauro» do workflow «Verificar documentação» cria uma cópia temporária do repositório, restaura-a num segundo diretório e compara o commit. O resultado cobre esse ensaio do Git.

### Exemplo fictício

```text
OK · Documentação · Ligações e PNG verificados
```

Lê pela ordem **resultado**, **etapa** e **detalhe**. Para investigar uma falha, confirma primeiro a data e a versão, depois abre o primeiro passo que falhou.

## Cuidados

O ensaio do Git usa ficheiros temporários. Os resultados do infográfico são fictícios. Para experimentar uma comparação de conteúdo, usa o [ensaio local com dados de exemplo](docs/arquivo-visual.md#como-ler-um-teste-do-escudo).

O [infográfico do ESCUDO](docs/mppt24-escudo-infografico.png) mostra um cenário fictício de monitorização e recuperação.

## Como ler um registo do ESCUDO

Os exemplos abaixo são fictícios. No servidor, confirma sempre a hora, a origem do evento e a operação a que diz respeito.

- **Sistema e serviços.** Procura o nome do serviço, a hora e o resultado. Um serviço pode estar parado por configuração. Se o arranque falhou, procura o erro dessa execução.
- **Rede e acesso.** Procura o tipo de evento e o resultado. Para interpretar uma ligação recusada, confirma a origem e o contexto.
- **Cópias e recuperação.** Procura o resultado da cópia e, separadamente, o registo do teste de restauro.
- **Monitorização e CORE.** Procura o estado e o dado que o justifica. `OK` indica que a verificação passou. `WARNING` assinala algo que merece atenção. `ERROR` indica que a verificação falhou. `UNKNOWN` indica dados insuficientes.

- **«AVISO · Rede · Dados de conectividade insuficientes».** Confirma se a recolha produziu dados na hora do aviso. Só então dá para avaliar a ligação.
- **«OK · Cópia concluída».** Confirma que a ferramenta terminou a cópia. Procura um registo separado de restauro para saber o que foi recuperado.
- **«ERRO · Serviço · Arranque falhou».** Confirma a hora e o serviço. Procura a primeira mensagem de erro dessa execução para perceber onde falhou.

## Guias dos repositórios públicos

O catálogo tem **20 entradas públicas**: 16 repositórios e quatro edições demonstrativas. O nome abre o guia. A ligação **Imagens e legendas** abre o arquivo visual de cada entrada.

### Começar e experimentar

- [MPPT24](https://github.com/mppt24/mppt24/blob/main/GUIA.md) — Escolher um percurso a partir do perfil. [Imagens e legendas](https://github.com/mppt24/mppt24/blob/main/docs/arquivo-visual.md)
- [MPPT24OS](https://github.com/mppt24/MPPT24OS/blob/main/GUIA.md) — Índice dos projetos e explicação dos registos do ESCUDO. [Imagens e legendas](https://github.com/mppt24/MPPT24OS/blob/main/docs/arquivo-visual.md)
- [MPPT24 CORE](https://github.com/mppt24/mppt24-core/blob/main/GUIA.md) — Entender os relatórios e correr os testes da base validada. [Imagens e legendas](https://github.com/mppt24/mppt24-core/blob/main/docs/arquivo-visual.md)
- [MPPT24 AGI Absoluta](https://github.com/mppt24/mppt24-agi-absoluta/blob/main/GUIA.md) — Experimentar o chat local, a calculadora e as conversões. [Imagens e legendas](https://github.com/mppt24/mppt24-agi-absoluta/blob/main/docs/arquivo-visual.md)
- [AI Hub Publish](https://github.com/mppt24/ai-hub-publish/blob/main/GUIA.md) — Testar a resposta da API local. Em avaliação. [Imagens e legendas](https://github.com/mppt24/ai-hub-publish/blob/main/docs/arquivo-visual.md)
- [AI Hub](https://github.com/mppt24/ai-hub/blob/main/GUIA.md) — Consultar o código e chegar ao guia de teste. Em avaliação. [Imagens e legendas](https://github.com/mppt24/ai-hub/blob/main/docs/arquivo-visual.md)

### Acompanhar o trabalho em curso

- [MPPT24 Bootstrap](https://github.com/mppt24/mppt24-bootstrap/blob/main/GUIA.md) — Preparação do arranque dos componentes. [Imagens e legendas](https://github.com/mppt24/mppt24-bootstrap/blob/main/docs/arquivo-visual.md)
- [Configuração do servidor](https://github.com/mppt24/mppt24-server-setup/blob/main/GUIA.md) — Esboços das rotinas de configuração e atualização. [Imagens e legendas](https://github.com/mppt24/mppt24-server-setup/blob/main/docs/arquivo-visual.md)
- [Rust no Termux](https://github.com/mppt24/rustlinux-termux-installer/blob/main/GUIA.md) — Esboços da verificação do ambiente e da instalação. [Imagens e legendas](https://github.com/mppt24/rustlinux-termux-installer/blob/main/docs/arquivo-visual.md)

### Consultar conceitos, histórico e proveniência

- [MPPT24 AGI Computer](https://github.com/mppt24/mppt24-agi-computer/blob/main/GUIA.md) — Conceito publicado. [Imagens e legendas](https://github.com/mppt24/mppt24-agi-computer/blob/main/docs/arquivo-visual.md)
- [RustLinux MPPT24](https://github.com/mppt24/RustLinux-mppt24/blob/main/GUIA.md) — Maquete publicada. [Imagens e legendas](https://github.com/mppt24/RustLinux-mppt24/blob/main/docs/arquivo-visual.md)
- [MPPT24OS · Arquivo](https://github.com/mppt24/MPPT24OS-Backup-2025-08-09/blob/main/GUIA.md) — Arquivo histórico e demonstração fictícia de cópia e restauro. [Imagens e legendas](https://github.com/mppt24/MPPT24OS-Backup-2025-08-09/blob/main/docs/arquivo-visual.md)
- [mpptOS](https://github.com/mppt24/mpptOS/blob/master/GUIA.md) — Registo inicial. [Imagens e legendas](https://github.com/mppt24/mpptOS/blob/master/docs/arquivo-visual.md)
- [Teste SSH](https://github.com/mppt24/teste-ssh/blob/main/GUIA.md) — Repositório de teste. [Imagens e legendas](https://github.com/mppt24/teste-ssh/blob/main/docs/arquivo-visual.md)
- [LOIC](https://github.com/mppt24/LOIC/blob/master/GUIA.md) — Histórico e proveniência do fork. [Imagens e legendas](https://github.com/mppt24/LOIC/blob/master/docs/arquivo-visual.md)
- [Slowloris](https://github.com/mppt24/slowloris/blob/master/GUIA.md) — Histórico e proveniência do fork. [Imagens e legendas](https://github.com/mppt24/slowloris/blob/master/docs/arquivo-visual.md)

### Edições demonstrativas com dados fictícios

Estas quatro edições podem ser lidas no navegador, sem conta, instalação ou acesso a um servidor.

- [MPPT · Organizar um projeto](docs/demos/organizar-projeto/GUIA.md) — Um inventário fictício de livros, com um objetivo e uma verificação simples. [Imagens e legendas](docs/demos/organizar-projeto/arquivo-visual.md)
- [GitHub Desktop · Exercício](docs/demos/github-desktop/GUIA.md) — Uma alteração fictícia num ficheiro e o seu registo no histórico. [Imagens e legendas](docs/demos/github-desktop/arquivo-visual.md)
- [Rust no Termux · Ensaio](docs/demos/rust-no-termux/GUIA.md) — Um exemplo de como ler e registar o resultado de uma verificação. [Imagens e legendas](docs/demos/rust-no-termux/arquivo-visual.md)
- [MPPT24 CORE · Ler um relatório](docs/demos/ler-relatorio-core/GUIA.md) — Um relatório fictício que distingue uma observação concluída de dados em falta. [Imagens e legendas](docs/demos/ler-relatorio-core/arquivo-visual.md)

O [catálogo JSON](docs/guias.json) contém as mesmas ligações num formato que outras ferramentas podem ler.

## Materiais antigos

- A pasta `mpptOS/` guarda o apontamento inicial. Para entender a sequência do projeto, consulta o [guia histórico do mpptOS](https://github.com/mppt24/mpptOS/blob/master/GUIA.md).
- A pasta `teste-ssh/` guarda uma nota de teste. Para perceber a sua finalidade, consulta o [guia do teste SSH](https://github.com/mppt24/teste-ssh/blob/main/GUIA.md).
- A pasta `Transferências/` guarda uma cópia da apresentação do AGI Computer e uma versão simulada do RustLinux. As páginas atuais explicam o que se consegue ver ou experimentar. [Conceito AGI Computer](https://github.com/mppt24/mppt24-agi-computer) · [Maquete RustLinux](https://github.com/mppt24/RustLinux-mppt24)
- A pasta `trabalhos-do-chatgpt/` contém só um apontamento. Para encontrar os trabalhos publicados e os seus guias, volta ao [catálogo da página](#guias-dos-reposit%C3%B3rios-p%C3%BAblicos).

## Resumo visual

[![MPPT24OS. Índice e estado dos projetos. Actions: documentação. Backup exige prova de restauro.](docs/guia-visual.png)](docs/guia-visual.png)

</div>
