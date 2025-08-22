# GeradorRelatorioVendas - Java

## Sobre

Este projeto foi desenvolvido para praticar leitura e escrita de arquivos em Java, utilizando listas, manipulação de strings e **formatação de saída**.  
Ele lê um arquivo CSV contendo produtos (nome, preço e quantidade), processa os dados e gera um relatório resumido em outro arquivo CSV com o valor total das vendas de cada produto.

## Funcionalidades

- Ler dados de produtos a partir de um arquivo CSV  
- Criar objetos `Product` com nome, preço e quantidade  
- Calcular automaticamente o valor total de cada produto (`preço * quantidade`)  
- Gerar uma pasta `out` dentro do diretório de origem  
- Criar um arquivo `summary.csv` contendo o nome do produto e o valor total formatado  
- Saída formatada com duas casas decimais  

## Como usar

1. Compile o projeto no Eclipse, IntelliJ ou IDE de sua preferência.  
2. Execute a classe `Program`.  
3. Informe o caminho completo do arquivo CSV de entrada.  
   - Exemplo de conteúdo do arquivo CSV:  
     ```
     TV,1000.00,2
     Mouse,40.00,5
     Tablet,350.50,3
     ```
4. O programa criará uma pasta `out` no mesmo diretório do arquivo de entrada.  
5. Dentro dela será gerado o arquivo `summary.csv` com o resultado.  
   - Exemplo de saída:  
     ```
     TV,2000.00
     Mouse,200.00
     Tablet,1051.50
     ```

## Tecnologias

- Java (versão 8+)  
- Manipulação de arquivos (`BufferedReader`, `BufferedWriter`)  
- Listas (`ArrayList`)  
- Programação orientada a objetos (POO)  

## Autor

MicheL-Frr
