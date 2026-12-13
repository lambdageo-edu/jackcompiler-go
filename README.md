# jackcompiler-go

Compilador da linguagem Jack para o código da máquina virtual (VM) do nand2tetris, escrito em Go. Lê arquivos `.jack` e gera os `.vm` correspondentes.

Faz parte do material da disciplina de Compiladores da UFMA, que segue o curso [nand2tetris](https://www.nand2tetris.org/) (*The Elements of Computing Systems*, Nisan e Schocken). Corresponde aos projetos 10 e 11 do curso.

## Como compilar e rodar

Requer Go (o `go.mod` declara Go 1.18).

```bash
go build -o jackcompiler .
./jackcompiler <arquivo.jack ou pasta>
```

Ou, sem gerar o executável, com o exemplo do repositório:

```bash
go run . Main.jack
```

- Com um arquivo, gera o `.vm` ao lado dele.
- Com uma pasta, compila cada `.jack` dela.

O resultado roda no VM Emulator do nand2tetris (abra a pasta com os `.vm`).

## Estrutura

| Pacote | Papel |
|---|---|
| `lexer/` | análise léxica |
| `token/` | tipos de token |
| `parser/` | análise sintática descendente recursiva e geração de código |
| `symboltable/` | tabela de símbolos |
| `vmwriter/` | escrita dos comandos VM |
| `xmlwriter/` | saída em XML da árvore sintática (projeto 10) |
| `jackcompiler.go` | linha de comando: arquivo ou pasta |

<!-- CONFERIR: a saída XML existe no código, mas o parser fixa a saída em VM (p.output = VM); não há opção de linha de comando para o XML. -->
<!-- CONFERIR: go test ./lexer/ não compila hoje (usa token.KEYWORD e token.SYMBOL, que não existem mais no pacote token). -->

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE).
