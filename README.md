# Advent of Code 2025

Este repositório contém as soluções para os desafios do [Advent of Code 2025](https://adventofcode.com/2025), implementadas em Go.

## 📋 Sobre o Projeto

O Advent of Code é um calendário de advento anual com desafios de programação. Este projeto contém as soluções desenvolvidas para os desafios de 2025, organizadas por dia.

## 🏗️ Estrutura do Projeto

```
adventOfCode2025/
├── dayOne/
│   ├── go.mod
│   └── main.go
├── dayTwo/
│   ├── go.mod
│   ├── main.go
│   ├── partOne.go
│   └── partTwo.go
├── dayThree/
│   ├── go.mod
│   ├── main.go
│   └── partOne.go
└── README.md
```

Cada dia possui:

- Um módulo Go independente (`go.mod`)
- Um arquivo `main.go` que orquestra a execução das partes
- Arquivos separados para cada parte do desafio (quando aplicável)

## 🚀 Como Executar

### Pré-requisitos

- [Go](https://golang.org/) versão 1.25.0 ou superior

### Executando os Desafios

Para executar um desafio específico, navegue até o diretório correspondente e execute:

```bash
cd dayOne
go run main.go
```

ou

```bash
cd dayTwo
go run main.go
```

ou

```bash
cd dayThree
go run main.go
```

### Selecionando a Parte a Executar

Alguns desafios têm múltiplas partes. Para selecionar qual parte executar, edite o arquivo `main.go` correspondente e altere a variável `qualExecutar`:

```go
qualExecutar := 1  // Para executar a Parte 1
qualExecutar := 2  // Para executar a Parte 2
```

## 📝 Desafios Implementados

### Dia 1

- **Descrição**: Problema relacionado a contagem de zeros em um dial
- **Arquivo**: `dayOne/main.go`

### Dia 2

- **Parte 1**: Problema relacionado a números com metades iguais
- **Parte 2**: Problema relacionado a padrões repetitivos em números
- **Arquivos**: `dayTwo/partOne.go`, `dayTwo/partTwo.go`

### Dia 3

- **Parte 1**: Problema relacionado a encontrar o maior número e o segundo maior número em strings
- **Arquivo**: `dayThree/partOne.go`

## 🔧 Tecnologias Utilizadas

- **Go 1.25.0**: Linguagem de programação utilizada para implementar as soluções

## 📚 Recursos

- [Advent of Code 2025](https://adventofcode.com/2025)
- [Documentação do Go](https://golang.org/doc/)

## 📄 Licença

Este projeto é pessoal e foi criado para fins educacionais e de prática de programação.
