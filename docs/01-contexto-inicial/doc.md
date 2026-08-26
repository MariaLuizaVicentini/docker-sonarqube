# Configurando o Docker no repositório que será analisado pelo SonarQube

Nesta etapa, o objetivo é executar o Sonar Scanner dentro de um container Docker, apontando para o projeto que deverá ser analisado.

`Sonar Scanner`
- É a ferramenta responsável por ler o código fonte, aplicar as regras de análise e gerar o relatório.

`Usamos o Sonar Scanner dentro do container`
- Assim, não precisamos instalar o Scanner diretamente no sistema operacional/máquina física.
- Ele vai rodar em um ambiente fechado e temporário, fornecido pelo Docker, garantindo que funcione igual em qualquer computador.


`Sonar Scanner precisa apontar pro projeto`
- Temos que indicar ao scanner onde está a pasta do projeto.
- O Scanner vive em uma bolha isolada (container), por padrão ele não enxerga nada que esteja fora da bolha dele.
- Usamos o volume para criar uma ponte entre a pasta do projeto na nossa máquina e a pasta dentro do container do scanner.
- O volume permite espelhar a pasta do seu computador para dentro do container, permitindo que o Scanner acesse o código-fonte do projeto.

### Essa config permite que o fluxo abaixo ocorra bem:
```
1 - SonarQube está rodando local na porta 9000
- É a interface que permite visualizarmos o relatório de qualidade do código analisado. 

2 - Iniciamos um container do Sonar Scanner
- Esse container lê o código do projeto e processa as regras de qualidade. 

3 - O scanner envia os resultados prontos de volta para o SonarQube local para visualizarmos no navegador.
```