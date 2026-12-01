# Demonstrações públicas MPPT24

Quatro exemplos fictícios para perceber o que cada projeto ensina. Podes ler todos os exemplos no navegador, sem conta, instalação ou ligação a um servidor.

| Demonstração | O que se vê |
| --- | --- |
| [Organizar um projeto](#organizar-um-projeto) | Um objetivo, um ficheiro e uma forma de verificar o resultado |
| [GitHub Desktop](#github-desktop) | Uma alteração de exemplo, um commit e a sua entrada no histórico |
| [Rust no Termux](#rust-no-termux) | Um registo simulado de verificação do ambiente |
| [MPPT24 CORE](#mppt24-core) | Uma observação e a explicação do estado resultante |

## Visita guiada

Este percurso pode ser feito no navegador, mesmo num telemóvel.

1. Abre o [guia de leitura de um relatório CORE](demos/ler-relatorio-core/GUIA.md). Encontra a diferença entre `OK` e `UNKNOWN`.
2. Abre [Imagens e legendas](demos/ler-relatorio-core/arquivo-visual.md). Compara o infográfico dos passos com a ficha do resultado. A ficha mostra uma observação concluída e outra com dados em falta.
3. Consulta a [alteração que publicou as quatro demonstrações](https://github.com/mppt24/MPPT24OS/pull/8). Em **Files changed**, podes ver os ficheiros que foram acrescentados. Em **Checks**, podes consultar a verificação automática da documentação.

No fim, deves conseguir explicar por que motivo `UNKNOWN` indica informação insuficiente e localizar onde a demonstração foi publicada.

## Organizar um projeto

[Guia da demonstração](demos/organizar-projeto/GUIA.md) · [Imagens e legendas](demos/organizar-projeto/arquivo-visual.md)

Imagina um inventário pessoal de livros. O objetivo é conseguir encontrar um livro pelo seu título.

- **Ficheiro de exemplo.** `livros.txt` contém uma única entrada, «Livro A».
- **Alteração.** Acrescentar «Livro B» e registar a mudança como «Adicionar segundo livro».
- **Verificação.** A lista passa a mostrar os dois títulos. O resumo da mudança permite perceber o que aconteceu.

## GitHub Desktop

[Guia da demonstração](demos/github-desktop/GUIA.md) · [Imagens e legendas](demos/github-desktop/arquivo-visual.md)

Numa pasta de ensaio fictícia, um ficheiro chamado `exemplo.txt` passa de «Rascunho» para «Texto revisto». A vista **Changes** apresenta a linha alterada. O commit «Rever frase de exemplo» aparece depois em **History**. A primeira vista responde à pergunta «o que mudei?» e a segunda a «o que ficou registado?».

## Rust no Termux

[Guia da demonstração](demos/rust-no-termux/GUIA.md) · [Imagens e legendas](demos/rust-no-termux/arquivo-visual.md)

O exemplo seguinte ilustra como descrever o resultado de uma verificação no Android.

| Verificação simulada | Resultado de exemplo | Interpretação |
| --- | --- | --- |
| O compilador responde? | Sim | O compilador está disponível no ambiente de ensaio. |
| O gestor de projetos responde? | Sim | A ferramenta de gestão de projetos está disponível. |
| Foi verificado um programa completo? | Por testar | Falta compilar e executar um programa de exemplo. |

A documentação da [edição pública de Rust no Termux](https://github.com/mppt24/rustlinux-termux-installer) identifica o canal oficial e o estado do módulo.

## MPPT24 CORE

[Guia da demonstração](demos/ler-relatorio-core/GUIA.md) · [Imagens e legendas](demos/ler-relatorio-core/arquivo-visual.md)

```mermaid
flowchart TD
    Dados["Recolher observações fictícias"] --> Validar["Verificar se os dados estão completos"]
    Validar --> Disponivel{"Há dados suficientes?"}
    Disponivel -->|Sim| OK["Relatar o resultado observado"]
    Disponivel -->|Não| UNKNOWN["Indicar o que falta verificar"]
```

Num exemplo fictício, o observador da memória devolve dados suficientes e o da rede não consegue recolher um resultado. O relatório pode apresentar `OK` para a memória e `UNKNOWN` para a rede, com uma explicação para cada estado. O quadro resume a ideia do processo. O [arquivo visual do CORE público](https://github.com/mppt24/mppt24-core/blob/main/docs/arquivo-visual.md#como-funciona-o-core) mostra o percurso completo.

[Voltar ao guia do portal](../GUIA.md)
