# Arquivo visual · MPPT24OS

Projetos MPPT24 e inventários do servidor ESCUDO.

**Estado:** Portal público.

## Inventário do ESCUDO de 1 de dezembro de 2026

[![Inventário do ESCUDO de 1 de dezembro de 2026](mppt24-escudo-infografico-2026-12-01.webp)](mppt24-escudo-infografico-2026-12-01.webp)

Mostra o software documentado, as contagens do conjunto monitorizado e o estado dos restauros. Consulta a [transcrição](../README.md#software-do-escudo-em-texto).

## Infográfico do guia

[![Infográfico do guia](guia-visual.png)](guia-visual.png)

Resumo visual do âmbito do repositório e dos primeiros passos de leitura.

## Inventário histórico do ESCUDO de 21 de novembro de 2026

[![Inventário histórico do ESCUDO de 21 de novembro de 2026](mppt24-escudo-infografico.png)](mppt24-escudo-infografico.png)

Edição anterior do inventário, conservada para comparação com a de 1 de dezembro.

## Como ler o estado do ESCUDO

```mermaid
flowchart TD
    Servidor["Servidor a funcionar"] --> Observacao["Monitorização e auditoria"]
    Servidor --> Copia["Cópia diária cifrada com Borg"]
    Observacao --> Estado["Estado dos serviços e dos discos"]
    Copia --> Destino["Segundo computador"]
    Destino --> Teste["Teste de restauro"]
    Teste --> Prova["Resultado registado separadamente"]
```

O inventário regista o estado observado numa data. Por exemplo, **0 unidades em falha** descreve o conjunto monitorizado. Uma cópia concluída regista que a tarefa de cópia terminou. O teste de restauro verifica, separadamente, se foi possível recuperar dados.

**Onde confirmar:** o inventário de 1 de dezembro regista o teste de restauro de 30 de novembro e indica que o restauro integral continua por validar. O [guia de leitura dos registos](../GUIA.md#como-ler-um-registo-do-escudo) traz mais exemplos.

## Mapa do repositório

[![Mapa de navegação com os pontos de entrada descritos a seguir.](mapa-do-repositorio.png)](mapa-do-repositorio.png)

Diagrama editorial preparado a partir dos ficheiros versionados. As ligações a seguir reproduzem o percurso em texto.

- [Portal](../README.md) · Projetos e inventário em texto.
- [Catálogo](../docs/guias.json) · Lista estruturada dos guias públicos.
- [ESCUDO](../docs/mppt24-escudo-infografico-2026-12-01.webp) · Inventário de 1 de dezembro de 2026.

[Voltar ao guia](../GUIA.md) · [Apresentação do repositório](../README.md)
