# Executando o Sonar Scanner com Docker

Abra o terminal dentro da pasta raiz do projeto que deseja analisar.

Exemplo:

```bash
cd meu-projeto
```

Depois, execute o comando:

```bash
docker container run --rm \
  --network=host \
  -e SONAR_HOST_URL=http://localhost:9000 \
  -e SONAR_SCANNER_OPTS="-Xmx512m" \
  -v "$(pwd):/usr/src" \
  sonarsource/sonar-scanner-cli \
  -Dsonar.projectKey=multi2-src-utils-apiError \
  -Dsonar.sources=src/utils/apiError.ts \
  -Dsonar.typescript.tsconfigPath=tsconfig.sonar.json \
  -Dsonar.exclusions=**/node_modules/**,**/dist/**,**/widget/**,**/widget-leadone/** \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=seu_token
```

## Parâmetros principais

### `docker container run`

Cria e executa um container a partir da imagem informada.

### `--rm`

Remove automaticamente o container quando o Scanner terminar a execução.

### `--network=host`

Permite que o container utilize a rede do host, possibilitando o acesso ao SonarQube executado localmente na porta `9000`.

### `-e SONAR_HOST_URL=http://localhost:9000`

Define a URL do SonarQube utilizada pelo Scanner.

### `-e SONAR_SCANNER_OPTS="-Xmx512m"`

Define opções da JVM utilizadas pelo Sonar Scanner. Neste caso, limita o uso máximo de memória para `512 MB`.

### `-v "$(pwd):/usr/src"`

Monta a pasta atual do computador dentro do container em `/usr/src`.

É dessa pasta que o Scanner terá acesso aos arquivos do projeto.

### `sonarsource/sonar-scanner-cli`

É a imagem Docker que contém o Sonar Scanner CLI.

### `-Dsonar.projectKey=multi2-src-utils-apiError`

Define a chave do projeto no SonarQube.

Essa chave identifica para qual projeto os resultados da análise serão enviados.

### `-Dsonar.sources=src/utils/apiError.ts`

Define o arquivo ou diretório que será analisado.

Neste exemplo, somente o arquivo `src/utils/apiError.ts` será informado como fonte para a análise.

### `-Dsonar.typescript.tsconfigPath=tsconfig.sonar.json`

Define o arquivo de configuração do TypeScript que será utilizado durante a análise.

### `-Dsonar.exclusions=...`

Define arquivos e diretórios que devem ser excluídos da análise.

Neste exemplo:

```text
node_modules
dist
widget
widget-leadone
```

### `-Dsonar.host.url=http://localhost:9000`

Define o endereço do servidor SonarQube para o qual o Scanner enviará os resultados.

### `-Dsonar.login=seu_token`

Define o token utilizado para autenticar o Scanner no SonarQube.

Substitua `seu_token` pelo token utilizado no seu ambiente.

---

# Analisando um arquivo específico

Para analisar um arquivo específico, informe o caminho em:

```bash
-Dsonar.sources=caminho/do/arquivo.ts
```

Exemplo:

```bash
-Dsonar.sources=src/utils/inboxTourNavigation.ts
```

Outra opção é utilizar `sonar.inclusions` para definir especificamente o que deve entrar na análise:

```bash
-Dsonar.inclusions=src/utils/inboxTourNavigation.ts
```

---

# Resultado

Depois que o Scanner finalizar a execução, os resultados da análise estarão disponíveis no SonarQube:

```text
http://localhost:9000
```

## Resumo

* O **Docker** executa o Sonar Scanner.
* O **volume** disponibiliza o código do projeto para o container.
* `sonar.sources` define os arquivos ou diretórios analisados.
* `sonar.exclusions` define o que deve ser ignorado.
* O **Sonar Scanner** envia os resultados para o SonarQube.
* O **SonarQube** exibe os resultados da análise.
