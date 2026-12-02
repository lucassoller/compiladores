# Compilador - Linguagem 2024++2

Implementação completa de um compilador funcional para a linguagem **2024++2**, desenvolvido em **C++** utilizando **Flex** e **Bison** para a disciplina de **Compiladores (INF01147)** do Instituto de Informática da **UFRGS** (2024/2).

## Etapas Implementadas

1. **Análise Léxica:** Reconhecimento de tokens, palavras reservadas, literais, identificadores, comentários e inicialização da tabela de símbolos (`Flex`).
2. **Análise Sintática:** Validação da gramática da linguagem e preenchimento dos tipos na tabela de símbolos (`Bison`).
3. **Árvore Sintática Abstrata (AST):** Construção da AST durante o *parsing* e rotina de descompilação para geração de código-fonte equivalente.
4. **Análise Semântica:** Verificação de declarações, escopo, compatibilidade de tipos (`int`, `char`, booleanos), índices de vetores e parâmetros de funções.
5. **Geração de Código Intermediário:** Tradução da AST para lista de instruções de três endereços (**TACs**), com geração automática de variáveis temporárias e *labels*.
6. **Geração de Código Assembly:** Tradução das TACs e da tabela de símbolos para código **Assembly (AT&T)** compatível com o montador do `gcc` em ambiente Linux.

## Tecnologias Utilizadas

- **C++ (STL)**
- **Flex** (Análise Léxica)
- **Bison / Yacc** (Análise Sintática)
- **GCC / Make** (Compilação e montagem de Assembly)

## Como Compilar e Executar

Em um ambiente **Linux** com `g++`, `flex`, `bison` e `make` instalados:

### 1. Compilação
Na raiz do projeto (ou na pasta da etapa desejada), execute:
```bash
make
```
*(Para limpar os arquivos gerados, utilize `make clean`).*

### 2. Execução
Execute o compilador passando o arquivo de código-fonte de entrada:
```bash
./etapa6 programa_fonte.txt
```

### Códigos de Retorno
- `0`: Compilação concluída com sucesso.
- `1`: Arquivo de entrada não informado.
- `2`: Arquivo inexistente.
- `3`: Erro de sintaxe.
- `4`: Erro semântico.