# Arquivo visual · MPPT24OS

Projetos MPPT24 e demonstrações públicas com dados fictícios.

## Cenário ilustrado do ESCUDO

[![Três etapas fictícias: observar um serviço, indicar dados em falta e comparar um ficheiro recuperado.](mppt24-escudo-infografico.png)](mppt24-escudo-infografico.png)

A [descrição em texto](../README.md#software-do-escudo-em-texto) explica o resultado de cada etapa.

## Infográfico do guia

[![Infográfico do guia público do MPPT24OS.](guia-visual.png)](guia-visual.png)

Mostra onde começar e como ler as verificações dos projetos.

## Como ler um teste do ESCUDO

```mermaid
flowchart TD
    Dados["Ficheiro de exemplo"] --> Copia["Criar cópia"]
    Copia --> Teste["Recuperar para uma pasta de teste"]
    Teste --> Comparar{"O conteúdo coincide?"}
    Comparar -->|Sim| OK["Recuperação da amostra confirmada"]
    Comparar -->|Não| Falha["Investigar a diferença"]
```

Uma cópia concluída indica que a tarefa de cópia terminou. Um teste de restauro permite confirmar se a amostra foi recuperada e se o conteúdo coincide. O ensaio abaixo usa apenas um ficheiro criado numa pasta temporária. Podes corrê-lo com Python 3, sem rede nem permissões administrativas.

```python
from hashlib import sha256
from pathlib import Path
from shutil import copyfile
from tempfile import TemporaryDirectory

with TemporaryDirectory() as pasta:
    raiz = Path(pasta)
    origem = raiz / "exemplo.txt"
    copia = raiz / "copia.txt"
    recuperado = raiz / "recuperado.txt"
    origem.write_text("Amostra de demonstração\n", encoding="utf-8")
    copyfile(origem, copia)
    copyfile(copia, recuperado)
    original = sha256(origem.read_bytes()).hexdigest()
    teste = sha256(recuperado.read_bytes()).hexdigest()
    assert original == teste
    print("OK · conteúdo recuperado igual ao original")
```

**Resultado esperado:** `OK · conteúdo recuperado igual ao original`. O resultado comprova a comparação desta amostra. A [verificação automática do repositório](https://github.com/mppt24/MPPT24OS/actions/workflows/ci.yml) testa também a recuperação de uma cópia temporária do próprio repositório Git.

## Mapa do repositório

[![Mapa de navegação do portal, dos guias e do exemplo do ESCUDO.](mapa-do-repositorio.png)](mapa-do-repositorio.png)

- [Portal](../README.md) · Projetos e pontos de entrada.
- [Catálogo](guias.json) · Lista estruturada dos guias públicos.
- [ESCUDO](mppt24-escudo-infografico.png) · Exemplo de monitorização e restauro.

[Voltar ao guia](../GUIA.md)
