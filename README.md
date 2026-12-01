<div lang="pt-PT">

# MPPT24OS

Projetos Linux para proteger uma rede doméstica, acompanhar a saúde de um servidor e experimentar aplicações de IA local.

## Explorar os projetos

### Ver no navegador

- **Primeira visita.** Segue um exemplo desde a explicação visual até ao pull request que a publicou. [Fazer a visita guiada](docs/demonstracoes-publicas.md#visita-guiada)

- **Monitorização e restauro.** Vê o que um estado de serviço indica e como se confirma que um ficheiro foi recuperado. [Ver o cenário ilustrado do ESCUDO](#mppt24-escudo)
- **Quatro demonstrações com dados fictícios.** Organizar um projeto, registar uma alteração no GitHub Desktop, interpretar um ensaio de Rust no Termux e ler um relatório do CORE. [Abrir as demonstrações](docs/demonstracoes-publicas.md)

### Experimentar no computador

- **AGI Absoluta.** Experimenta um protótipo de chat local com calculadora, conversor de unidades e respostas por tema. [Ver exemplos do chat](https://github.com/mppt24/mppt24-agi-absoluta#exemplos-do-chat) · [Instalar e experimentar](https://github.com/mppt24/mppt24-agi-absoluta#experimentar)
- **MPPT24 CORE.** Corre o sistema de observação Linux num ambiente isolado e consulta os resultados dos testes. [Primeiros passos no CORE](https://github.com/mppt24/mppt24-core#primeiros-passos)

[Ver o catálogo completo: 16 repositórios e 4 demonstrações](GUIA.md#guias-dos-reposit%C3%B3rios-p%C3%BAblicos) · [Aprender a ler os resultados dos testes](GUIA.md#como-ler-os-registos)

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

O projeto junta proteção de rede, monitorização e recuperação de dados. O cenário abaixo demonstra essas funções com dados fictícios e pode ser lido sem acesso a um servidor.

![Infográfico do ESCUDO com três etapas simuladas: observar um serviço, assinalar dados em falta e comparar um ficheiro recuperado.](docs/mppt24-escudo-infografico.png)

[Ver infográfico em tamanho completo](docs/mppt24-escudo-infografico.png) · [Ler o exemplo em texto](#software-do-escudo-em-texto)

### Software do ESCUDO em texto

Neste cenário, as ferramentas são agrupadas pela sua função.

| Função | Exemplo fictício | Como interpretar o resultado |
| --- | --- | --- |
| Proteção de acesso | O serviço de exemplo recusa um pedido sem permissão. | A política foi aplicada ao pedido ensaiado. |
| Monitorização | Um serviço responde, mas um sensor deixou de enviar resultados. | Há prova de que o serviço respondeu. Para o sensor, faltam dados. |
| Cópia e restauro | Um ficheiro de ensaio foi recuperado para uma pasta de teste. | Uma soma SHA-256 igual indica que o conteúdo do ficheiro ensaiado coincide com o original. |

O [arquivo visual](docs/arquivo-visual.md#como-ler-um-teste-do-escudo) inclui um ensaio repetível que cria os próprios dados de exemplo e compara o ficheiro recuperado. O [guia de leitura dos registos](GUIA.md#como-ler-um-registo-do-escudo) explica como distinguir o resultado da cópia da prova de recuperação.

## Materiais antigos neste repositório

As pastas antigas guardam apontamentos, cópias de apresentações e uma maquete. Se chegaste pelo separador **Code** e abriste uma dessas pastas, o guia indica o projeto atual correspondente. [Encontrar o projeto atual a partir de uma pasta antiga](GUIA.md#materiais-antigos)

## Contribuir

Para uma dúvida, sugestão ou erro público, abre um tópico no repositório do componente. Se a dúvida for sobre este índice, usa os [tópicos do MPPT24OS](https://github.com/mppt24/MPPT24OS/issues).

Num erro, indica o que tentaste fazer, o que esperavas e o que aconteceu. Acrescenta a versão e uma mensagem de exemplo quando isso ajudar a reproduzir. Para uma falha de segurança no CORE, usa o [canal indicado na política de segurança](https://github.com/mppt24/mppt24-core/blob/main/SECURITY.md).

## Licenças

O MPPT24OS usa [MIT](LICENSE). O MPPT24 CORE usa [AGPL-3.0](https://github.com/mppt24/mppt24-core/blob/main/LICENSE). Os módulos [Configuração do servidor](https://github.com/mppt24/mppt24-server-setup/blob/main/LICENSE) e [Rust no Termux](https://github.com/mppt24/rustlinux-termux-installer/blob/main/LICENSE) usam MIT. O AI Hub ainda não tem um ficheiro de licença publicado.

</div>
