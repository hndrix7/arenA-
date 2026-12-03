Arena+

Sistema web para gerenciamento de competições e campeonatos amadores, desenvolvido como projeto acadêmico da disciplina de Fábrica de Software da Univille.

Sobre o projeto

O Arena+ permite organizar campeonatos no formato de pontos corridos, facilitando o gerenciamento de equipes, atletas, partidas e resultados.

O sistema automatiza o cálculo da classificação, oferece consulta pública das competições e disponibiliza um painel de gerenciamento para os organizadores.

O projeto tem foco inicial nas modalidades de xadrez e robótica.

—————————————————————————

Funcionalidades

* Cadastro e autenticação de organizadores e diretores de equipe.
* Criação e gerenciamento de campeonatos.
* Cadastro de equipes e atletas.
* Inscrição de equipes em campeonatos.
* Geração automática ou cadastro manual de confrontos.
* Agendamento de partidas com data, horário e local.
* Registro, alteração e anulação de resultados com histórico.
* Cálculo automático da classificação e critérios de desempate.
* Consulta pública de campeonatos, partidas, resultados e classificações.
* Painel administrativo para organizadores.
* Calendário de partidas.

Tecnologias utilizadas

Back-end

Java 21
Spring Boot 3.5
Spring Data JPA / Hibernate
Spring Security

Front-end

HTML5
CSS3
JavaScript

Banco de dados

MySQL 8

Testes e ferramentas

JUnit 5
Mockito
Swagger
FullCalendar
Git e GitHub

—————————————————————————

Regras de pontuação

Resultado	Pontos
Vitória	3
Empate	1
Derrota	0

Em caso de empate na classificação, são considerados, nesta ordem:

1. Pontos.
2. Saldo de pontos.
3. Pontos marcados.
4. Número de vitórias.
5. Ordem de inscrição.

—————————————————————————

Como executar o projeto

A aplicação foi preparada para execução local.

Pré-requisitos:

Java 21
MySQL 8
Maven

## Tutorial de Execução:

### 1. Instalar o Java 21 (JDK)

1. Baixe o **JDK 21** (Temurin): https://adoptium.net/temurin/releases/?version=21
   - **Windows:** instalador `.msi`. Na instalação, marque **"Set JAVA_HOME variable"** e **"Add to PATH"**.
   - **macOS:** instalador `.pkg` (Apple Silicon = `aarch64`, Intel = `x64`).
   - **Linux (Ubuntu):** `sudo apt install openjdk-21-jdk`
2. Feche e abra o terminal e confira:
   ```bash
   java -version
   ```
   Tem que aparecer `21.x`.

### 2. Instalar o Maven

- **Windows:** baixe o "Binary zip archive" em https://maven.apache.org/download.cgi, extraia em `C:\maven` e adicione `C:\maven\bin` na variável `Path` (Painel de Controle → Variáveis de ambiente).
- **macOS:** `brew install maven`
- **Linux:** `sudo apt install maven`

Confira com `mvn -v`.

> 💡 Se você usa **IntelliJ IDEA**, ele já vem com Maven embutido: pode pular este passo e abrir a pasta `backend` como projeto Maven.

### 3. Instalar o MySQL 8.0

1. Baixe o **MySQL Installer / MySQL Community Server 8.0** em https://dev.mysql.com/downloads/mysql/ (e, se quiser, o **MySQL Workbench**).
   - **macOS:** `brew install mysql@8.0` também funciona.
2. Durante a instalação, defina a **senha do usuário `root`** e anote.
3. Confira se o serviço está rodando:
   - **Windows:** "Serviços" → `MySQL80` em execução
   - **macOS (brew):** `brew services start mysql@8.0`
   - **Linux:** `sudo service mysql start`

### 4. Clonar o repositório

```bash
git clone https://github.com/<usuario-ou-organizacao>/<repositorio>.git
cd <repositorio>
git checkout <branch-de-entrega>
```

### 5. Criar o banco

**Pelo Workbench:** conecte como `root` → *File → Open SQL Script* → `database/01_schema.sql` → executar (ícone do raio).

**Pelo terminal** (na pasta do projeto):

```bash
mysql -u root -p < database/01_schema.sql
```

Deve aparecer a lista de tabelas no final. Não precisa inserir nenhum dado: o sistema cria os dados de demonstração sozinho.

### 6. Configurar a senha do banco

O back-end usa por padrão `root` / `root`. Se a sua senha do MySQL for outra, defina as variáveis antes de rodar:

**Windows (PowerShell):**

```powershell
$env:DB_USER="root"
$env:DB_PASSWORD="sua_senha"
```

**Windows (CMD):**

```cmd
set DB_USER=root
set DB_PASSWORD=sua_senha
```

**macOS / Linux:**

```bash
export DB_USER=root
export DB_PASSWORD=sua_senha
```

⚠️ Alternativa: editar spring.datasource.password em backend/src/main/resources/application.properties, **mas não suba a sua senha para o GitHub**.

### 7. Rodar a aplicação

```bash
cd backend
mvn spring-boot:run
```

Quando aparecer `Started ArenaPlusApplication`, abra:

| O quê | Endereço |
|---|---|
| Telas | http://localhost:8080/index.html |
| Swagger (documentação da API) | http://localhost:8080/swagger-ui.html |
| Teste rápido | http://localhost:8080/api/v1/health |

**Pela IDE:** abra a pasta `backend` (IntelliJ: *Open* → `backend/pom.xml` → *Open as Project*; VS Code: com o "Extension Pack for Java"; Eclipse: *Import → Existing Maven Projects*) e rode a classe `ArenaPlusApplication`. Configure `DB_PASSWORD` em *Run Configuration → Environment variables*, se precisar.

—————————————————————————

Equipe de desenvolvimento

Projeto desenvolvido por estudantes do curso de Engenharia de Software da Universidade da Região de Joinville (Univille).

Erick Lino Coquero
Luiz Felipe da Silva
Marcos Fábio
Emily Siqueira
Júlia Rocha
