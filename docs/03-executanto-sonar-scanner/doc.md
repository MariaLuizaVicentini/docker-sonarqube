
# Executando o Sonar Scanner com Docker

Abra o terminal dentro da pasta raiz do projeto que deseja analisar.

Exemplo:
```
cd meu-projeto
```

Depois execute:
```
docker container run --rm \
  --network=host \
  -e SONAR_HOST_URL=http://localhost:9000 \
  -v "$(pwd):/usr/src" \
  sonarsource/sonar-scanner-cli \
  -Dsonar.projectKey=conversao \
  -Dsonar.sources=. \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=SEU_TOKEN
```
`docker container run `
- criar e exe um container

`--rm`
- remove o container automaticamente quando scanner terminar

`--network=host \`
- permite que o container acese o sonarqube que esta rodando localmente na porta 9000

`-e SONAR_HOST_URL=http://localhost:9000`
- Define o endereço do SonarQube para o container.

`-v "$(pwd):/usr/src"`
- Disponibiliza a pasta atual do computador dentro do container.
- É dessa pasta que o Scanner irá ler o projeto.

`sonarsource/sonar-scanner-cli`
- É a imagem Docker que contém o Sonar Scanner.

`.projectKey=conversao`
- Informa qual projeto do SonarQube receberá os resultados.

`.sources=.`
- Indica quais arquivos serão analisados.

`.host.url=http://localhost:9000`
- Informa para qual servidor SonarQube o Scanner deve enviar os resultados.

`.login=seu_token`
- Informa o token utilizado para autenticar a análise.

---

# Resultado
Depois que o Scanner terminar, os resultados estarão disponíveis no projeto dentro do SonarQube: `http://localhost:9000`

Resumo:
- Ideia principal: o Docker executa o Scanner, o volume dá acesso ao código do projeto e o SonarQube recebe e exibe os resultados.