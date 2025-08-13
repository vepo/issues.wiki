# Design Original

O design original da aplicação foi feita usam o DeekSeek. Segue abaixo a transcrição da conversa

## Trascrição
> Oi, eu quero fazer um sistema de gestão de mudanças.  Quais são as principais funcionalidades de um?

Um sistema de gestão de mudanças (Change Management System) é essencial para controlar, rastrear e implementar alterações de forma organizada, especialmente em áreas como TI, projetos, operações e logística. Aqui estão as principais funcionalidades que você deve considerar:

### **1. Cadastro e Solicitação de Mudanças**  
- Formulário padronizado para solicitação de mudanças (RFC - *Request for Change*).  
- Campos obrigatórios como: descrição, impacto, urgência, solicitante e justificativa.  

### **2. Classificação e Priorização**  
- Categorização por tipo (emergencial, padrão, estratégica).  
- Níveis de prioridade (alta, média, baixa) e impacto (crítico, moderado, baixo).  

### **3. Análise de Impacto e Riscos**  
- Avaliação de como a mudança afeta processos, sistemas e stakeholders.  
- Identificação de riscos potenciais e planos de mitigação.  

### **4. Aprovação Workflow**  
- Fluxo de aprovação automatizado (com envolvimento do CAB - *Change Advisory Board*).  
- Notificações para aprovadores e responsáveis.  

### **5. Planejamento e Agendamento**  
- Cronograma de implementação (incluindo janelas de mudança).  
- Associação a recursos (equipe, ferramentas, orçamento).  

### **6. Comunicação e Notificações**  
- Alertas automáticos para stakeholders sobre status (pendente, aprovado, rejeitado).  
- Histórico de comunicação (e-mails, logs).  

### **7. Implementação e Testes**  
- Checklist de etapas para execução.  
- Registro de testes pós-implementação (rollback se necessário).  

### **8. Monitoramento e Relatórios**  
- Dashboard com métricas (ex.: taxa de sucesso, tempo médio de implementação).  
- Relatórios personalizados para auditoria e melhoria contínua.  

### **9. Integração com Outros Sistemas**  
- Conexão com ferramentas de ITSM (ex.: ServiceNow, Jira), ERP ou CMDB (*Configuration Management Database*).  

### **10. Histórico e Documentação**  
- Registro completo de todas as mudanças (com logs e versões).  
- Lições aprendidas e base de conhecimento para consulta futura.  

### **Bônus: Funcionalidades Avançadas**  
- **Automação:** Aprovações baseadas em regras pré-definidas.  
- **Simulação de Impacto:** Modelagem de cenários antes da implementação.  
- **Mobile Access:** Solicitações e aprovações via app.  

### **Exemplo de Ferramentas**  
- **ITSM:** ServiceNow, BMC Remedy.  
- **Ágeis:** Jira (com plugins como Jira Service Management).  
- **Open Source:** OTRS, iTop.  

Se seu foco é em **TI**, alinhe com ITIL ou COBIT. Se for para **gestão de projetos**, integre com metodologias como PMBOK ou Agile.  

Precisa de ajuda para definir escopo ou tecnologias? Posso detalhar mais!

> Então vamos fazer um Sistema de Gestão de Mudanças para metodologias ágil com workflow configurável. Pode ser similar a um Kanbam ou ele pode ser mais complexo, dando oportunidade ao usuário configurar os campos.
> 
> Agora me selecione um conjunto de funcionalidades para implementar do zero, sem uso de software terceiro, apenas frameworks para que consiga ter um prototipo funcional  (MVC) em um sprint de 1 pessoa.

Para criar um **Sistema de Gestão de Mudanças Ágil** com workflow configurável em um sprint solo (1 pessoa), vamos focar em um **MVP (Minimum Viable Product)** funcional usando um framework MVC.  

### **Escopo Simplificado para 1 Sprint (1-2 semanas)**  
**Tecnologias Recomendadas (Exemplo em PHP + JS):**  
- **Backend:** Laravel (MVC) ou Django (Python)  
- **Frontend:** Bootstrap + Vue.js/React (para dinamismo) ou apenas Blade (Laravel)  
- **Banco de Dados:** MySQL ou SQLite (simples para protótipo)  

---  

### **Funcionalidades Essenciais para o MVP**  
#### **1. Cadastro de Mudanças (RFC - Request for Change)**  
- Formulário dinâmico com campos personalizáveis (ex.: título, descrição, impacto, prioridade).  
- Opção de upload de anexos (ex.: documentos, imagens).  

#### **2. Workflow Configurável**  
- Definição de estágios (ex.: "To Do", "Análise", "Aprovação", "Implementação", "Concluído").  
- Permissão para arrastar cards entre colunas (estilo Kanban).  
- **Customização básica:** Nome dos estágios, ordem e responsáveis por etapa.  

#### **3. Aprovação e Notificações**  
- Sistema simples de aprovação (ex.: botão "Aprovar/Rejeitar" com comentários).  
- Notificações por e-mail ou no sistema (ex.: quando uma mudança muda de estágio).  

#### **4. Dashboard Básico**  
- Visão geral das mudanças por status (gráficos simples ou cards).  
- Filtros rápidos (ex.: por prioridade, solicitante).  

#### **5. Histórico e Logs**  
- Registro de alterações (ex.: "Mudança X aprovada por Y em DD/MM").  

---  

### **Opcionais (se sobrar tempo)**  
- **Automatização de regras:** Ex.: Mudanças de "alta prioridade" vão direto para o estágio "Aprovação CAB".  
- **Integração com ferramentas externas:** Webhooks para Slack/GitLab.  

---  

### **Como Implementar em Passos**  
1. **Modelagem do Banco de Dados:**  
   - Tabelas: `changes` (mudanças), `workflow_stages` (estágios), `users` (usuários).  
   - Relações: N-N entre mudanças e estágios.  

2. **Backend (Laravel Exemplo):**  
   - Rotas para CRUD de mudanças.  
   - Lógica de transição entre estágios (ex.: `ChangeController@moveToStage`).  

3. **Frontend:**  
   - Board Kanban com drag-and-drop (usando [SortableJS](https://github.com/SortableJS/Sortable) ou similar).  
   - Modal para edição rápida de campos.  

4. **Deploy Rápido:**  
   - Servidor local (XAMPP) ou cloud simples (Heroku, Railway).  

---  

### **Exemplo de Wireframe (Low-Code)**  
```plaintext
[TO DO]          [ANÁLISE]          [APROVAÇÃO]          [FEITO]
┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│ Mudança 1   │  │ Mudança 2   │  │             │  │ Mudança 3   │
│ (Prioridade │  │ (Aguardando │  │             │  │ (Concluída) │
│ Alta)       │  │ CAB)        │  │             │  └─────────────┘
└─────────────┘  └─────────────┘  └─────────────┘
```  

---  

### **Dica Final**  
Use **Laravel + Livewire** ou **Django + HTMX** para evitar complexidade com JS no primeiro protótipo. Se precisar de exemplos de código (ex.: modelo do banco ou controller), posso detalhar!  

Quer começar por alguma parte específica?

> Eu já decidi usar Quarkus como backend e Angular com front por uma limitação dos skills do time de desenvolvimento. Preciso que você me crie uma planilha com os tickets para desenvolvimento com ID, NOME e DESCRIÇÃO. Essa planilha precisa ser compatível com o LibreOffice calc

Aqui está uma planilha de tickets para desenvolvimento no formato **LibreOffice Calc (ODS)** ou **CSV**, compatível com seu stack (**Quarkus + Angular**).  

### **Planilha de Tickets (MVP para 1 Sprint)**  
*(Você pode copiar e colar em um arquivo `.ods` ou `.csv`)*  

| ID  | NOME                          | DESCRIÇÃO                                                                 |
|-----|-------------------------------|---------------------------------------------------------------------------|
| 1   | Modelagem do Banco de Dados   | Criar tabelas `changes`, `workflow_stages`, `users` e relações no Quarkus. |
| 2   | API REST (Quarkus)            | Implementar endpoints para CRUD de mudanças (`/api/changes`).             |
| 3   | Serviço de Workflow           | Lógica para transição entre estágios (ex.: `PATCH /api/changes/{id}/move`). |
| 4   | Frontend: Listagem Kanban     | Página Angular com colunas arrastáveis (usando `ngx-dnd` ou similar).     |
| 5   | Frontend: Formulário de Mudança | Componente Angular com campos dinâmicos (JSON configurável).              |
| 6   | Autenticação Básica           | Login simples (JWT + Quarkus Security).                                   |
| 7   | Notificações                  | Enviar e-mails/alerts quando mudança muda de estágio (ex.: SMTP).         |
| 8   | Dashboard                     | Gráfico simples (ex.: Chart.js) com status das mudanças.                  |
| 9   | Logs de Histórico             | Registrar alterações no BD (ex.: "Usuário X aprovou em DD/MM").           |
| 10  | Deploy Inicial                | Subir backend (Quarkus) e front (Angular) em servidor de teste.           |

---

### **Formato CSV (para importar em LibreOffice Calc)**  
```csv
ID,NOME,DESCRIÇÃO
1,Modelagem do Banco de Dados,"Criar tabelas `changes`, `workflow_stages`, `users` e relações no Quarkus."
2,API REST (Quarkus),"Implementar endpoints para CRUD de mudanças (`/api/changes`)."
3,Serviço de Workflow,"Lógica para transição entre estágios (ex.: `PATCH /api/changes/{id}/move`)."
4,Frontend: Listagem Kanban,"Página Angular com colunas arrastáveis (usando `ngx-dnd` ou similar)."
5,Frontend: Formulário de Mudança,"Componente Angular com campos dinâmicos (JSON configurável)."
6,Autenticação Básica,"Login simples (JWT + Quarkus Security)."
7,Notificações,"Enviar e-mails/alerts quando mudança muda de estágio (ex.: SMTP)."
8,Dashboard,"Gráfico simples (ex.: Chart.js) com status das mudanças."
9,Logs de Histórico,"Registrar alterações no BD (ex.: ""Usuário X aprovou em DD/MM"")."
10,Deploy Inicial,"Subir backend (Quarkus) e front (Angular) em servidor de teste."
```

---

### **Detalhes Adicionais**  
- **Prioridade:** Ordem numérica (1 = mais crítico).  
- **Tamanho dos Tickets:** Ajuste para caber em 1 sprint (ex.: dividir tickets 4 e 5 se necessário).  
- **Tecnologias Específicas:**  
  - Quarkus: Use Hibernate ORM para o banco e RESTEasy para APIs.  
  - Angular: Use `@angular/material` para UI e `rxjs` para estados.  

---

### **Próximos Passos**  
1. Importe o CSV no LibreOffice Calc (Arquivo > Abrir > Selecionar CSV).  
2. Adicione colunas extras conforme necessidade (ex.: `STATUS`, `RESPONSÁVEL`).  
3. Priorize com base nas dependências (ex.: Banco de Dados → API → Frontend).  

Quer que eu detalhe algum ticket específico (ex.: modelo do BD ou endpoint da API)?

> Senti falta de alguns tickets. O primeiro deles é o setup do projeto e da build do projeto. Pode me criar a descrição?

Ótimo ponto! Vamos adicionar **tickets de setup inicial** para garantir que o projeto tenha uma base sólida. Segue a atualização da planilha com os novos tickets (em **destaque**), mantendo a compatibilidade com LibreOffice Calc:

---

### **Planilha Atualizada (CSV)**  
```csv
ID,NOME,DESCRIÇÃO
0,Setup do Ambiente de Desenvolvimento,"Configurar JDK 17+, Maven, Node.js e IDE (ex.: VS Code) nas máquinas do time. Documentar requisitos."
1,Setup do Projeto Quarkus,"Criar projeto base com Quarkus CLI (ou Maven), configurar dependências (Hibernate, RESTEasy, JWT) e estrutura de pacotes."
2,Setup do Projeto Angular,"Criar projeto Angular com Angular CLI, configurar rotas básicas, HttpClient e UI Kit (ex.: Angular Material)."
3,Configuração da Build Integrada,"Criar scripts (Maven/NPM) para build conjunta (ex.: `mvn clean install` + `ng build`). Configurar proxy no Angular para API do Quarkus."
4,Modelagem do Banco de Dados,"Criar tabelas `changes`, `workflow_stages`, `users` e relações no Quarkus (usando Hibernate ORM)."
5,API REST (Quarkus),"Implementar endpoints para CRUD de mudanças (`/api/changes`)."
6,Serviço de Workflow,"Lógica para transição entre estágios (ex.: `PATCH /api/changes/{id}/move`)."
7,Frontend: Listagem Kanban,"Página Angular com colunas arrastáveis (usando `ngx-dnd` ou similar)."
8,Frontend: Formulário de Mudança,"Componente Angular com campos dinâmicos (JSON configurável)."
9,Autenticação Básica,"Login simples (JWT + Quarkus Security)."
10,Notificações,"Enviar e-mails/alerts quando mudança muda de estágio (ex.: SMTP)."
11,Dashboard,"Gráfico simples (ex.: Chart.js) com status das mudanças."
12,Logs de Histórico,"Registrar alterações no BD (ex.: ""Usuário X aprovou em DD/MM"")."
13,Deploy Inicial,"Subir backend (Quarkus) e front (Angular) em servidor de teste (ex.: Docker Compose ou Heroku)."
```

---

### **Detalhes dos Novos Tickets**  
| ID  | NOME                          | DESCRIÇÃO COMPLEMENTAR |  
|-----|-------------------------------|------------------------|  
| **0** | Setup do Ambiente de Dev      | Garantir que todos tenham JDK 17+, Node.js 18+, Maven e IDE configurados. |  
| **1** | Setup do Projeto Quarkus      | Comando: `mvn io.quarkus:quarkus-maven-plugin:create`. Configurar `application.properties` para banco de dados. |  
| **2** | Setup do Projeto Angular      | Comando: `ng new`. Configurar `proxy.conf.json` para evitar CORS. |  
| **3** | Build Integrada               | Exemplo: Script Maven que chama `ng build` e copia o output para `src/main/resources/public` do Quarkus. |  

---

### **Ajustes Recomendados**  
1. **Dependências:**  
   - Os tickets **0 a 3** devem ser feitos **antes** dos demais (pré-requisitos técnicos).  
2. **Critério de Conclusão:**  
   - Para ticket **1**: Projeto Quarkus roda localmente com `./mvnw quarkus:dev`.  
   - Para ticket **2**: Projeto Angular roda com `ng serve` e consegue chamar a API (via proxy).  

Quer que eu gere um arquivo `.ods` pronto ou detalhe mais algum ticket?

> Me gere a ordem de dependências de cada atividade

Aqui está a **ordem de dependências** entre os tickets, considerando o fluxo lógico para desenvolvimento do seu sistema com **Quarkus (backend) + Angular (frontend)**:

---

### **Diagrama de Dependências**  
```
[0] Setup Ambiente Dev  
 │  
 ├─ [1] Setup Quarkus → [3] Build Integrada → [13] Deploy  
 │   │  
 │   ├─ [4] Modelagem BD → [5] API REST → [6] Workflow  
 │   │                   │  
 │   │                   ├─ [7] Listagem Kanban (Angular)  
 │   │                   ├─ [8] Formulário Mudança (Angular)  
 │   │                   └─ [9] Autenticação JWT  
 │   │  
 │   └─ [10] Notificações (depende da API)  
 │  
 ├─ [2] Setup Angular → [3] Build Integrada  
     │  
     └─ [11] Dashboard (depende dos dados da API)  
         │  
         └─ [12] Logs Histórico (opcional no MVP)  
```

---

### **Tabela de Dependências Detalhada**  
| ID  | Ticket                        | Dependências (IDs) | Observações                         |  
|-----|-------------------------------|--------------------|-------------------------------------|  
| 0   | Setup Ambiente Dev            | -                  | Pré-requisito para tudo.            |  
| 1   | Setup Quarkus                 | 0                  | Requer JDK/Maven instalados.        |  
| 2   | Setup Angular                 | 0                  | Requer Node.js instalado.           |  
| 3   | Build Integrada               | 1, 2               | Unifica backend + frontend.         |  
| 4   | Modelagem BD                  | 1                  | Requer projeto Quarkus ativo.       |  
| 5   | API REST                      | 1, 4               | Depende das entidades do BD.        |  
| 6   | Serviço de Workflow           | 5                  | Usa endpoints da API.               |  
| 7   | Listagem Kanban               | 2, 5               | Consome API do Quarkus.             |  
| 8   | Formulário de Mudança         | 2, 5               | Envia dados para a API.             |  
| 9   | Autenticação JWT              | 1, 5               | Protege endpoints da API.           |  
| 10  | Notificações                  | 5, 6               | Acionada por mudanças de estágio.   |  
| 11  | Dashboard                     | 2, 5               | Visualiza dados da API.             |  
| 12  | Logs de Histórico             | 5, 9               | Opcional (pode ser pós-MVP).        |  
| 13  | Deploy Inicial                | 3                  | Requer build integrada funcionando. |  

---

### **Ordem Recomendada para Implementação**  
1. **Fase 1 (Infraestrutura):**  
   - 0 → 1 → 2 → 3 → 13 *(Setup e deploy básico)*  
2. **Fase 2 (Backend):**  
   - 4 → 5 → 6 → 9 → 10 *(API + regras de negócio)*  
3. **Fase 3 (Frontend):**  
   - 7 → 8 → 11 *(UI integrada com backend)*  
4. **Fase 4 (Opcional):**  
   - 12 *(logs históricos)*  

---

### **Exemplo de Sequência em Sprints**  
- **Sprint 1:** Tickets 0, 1, 2, 3, 4 → Ter um ambiente funcional com BD e API básica.  
- **Sprint 2:** Tickets 5, 6, 7, 8 → Fluxo completo de CRUD + Kanban.  
- **Sprint 3:** Tickets 9, 10, 11, 13 → Autenticação + notificações + deploy.  

---

### **Dica para Paralelização**  
- **Frontend (Angular):** Tickets 7, 8, 11 podem ser desenvolvidos em paralelo ao backend, usando **mock da API** (ex.: `json-server` ou `Angular in-memory-web-api`).  

Precisa de ajustes ou quer detalhar a ordem para um cenário específico?

> Por favor, gere um nome legal para o projeto. Eu quero que seja um nome de projeto open source e seja um nome interessante. Me gere uma lista de 10 nomes

Aqui está uma lista de **10 nomes criativos e open-source-friendly** para o seu projeto de **Sistema de Gestão de Mudanças Ágil**, combinando conceitos de flexibilidade, controle e inovação:

---

### **Lista de Nomes Sugeridos**  
1. **FlowForge**  
   - *Referência a "fluxo" (workflow) + "forjar" (construção ágil).*  

2. **ChangeCraft**  
   - *"Change" (mudança) + "Craft" (artesanato, habilidade).*  

3. **AgileShift**  
   - *Fusão de "Ágil" + "Shift" (mudança rápida).*  

4. **MorphoBoard**  
   - *Inspirado em "metamorfose" (transformação) + "board" (Kanban).*  

5. **NimbleFlow**  
   - *"Nimble" (ágil, ágil) + "Flow" (fluxo de trabalho).*  

6. **Rebase**  
   - *Termo do Git (reorganização de commits), simbolizando reestruturação controlada.*  

7. **PivotKit**  
   - *"Pivot" (mudança de direção estratégica) + "Kit" (ferramenta).*  

8. **Chameleon**  
   - *Metaforiza adaptabilidade (como um camaleão).*  

9. **Terraform**  
   - *Inspirado em "transformação" + jogo de palavras com "terraformar" (moldar processos).*  

10. **Vortex**  
    - *Sugere um "redemoinho" que organiza mudanças de forma dinâmica.*  

---

### **Critérios Usados**  
- **Memorabilidade:** Nomes curtos e fáceis de lembrar (ex.: FlowForge, Rebase).  
- **Relevância:** Relação com gestão de mudanças e agilidade (ex.: AgileShift, ChangeCraft).  
- **Originalidade:** Evitar conflitos com projetos existentes (verifique no GitHub).  
- **Open-Source Vibe:** Sons modernos e tech-friendly (ex.: NimbleFlow, MorphoBoard).  

---

### **Próximos Passos**  
1. Verifique a disponibilidade do nome no **GitHub** e em domínios (ex.: `flowforge.dev`).  
2. Consulte o time para votação (nomes com apelo visual/emocional tendem a ser mais adotados).  

Quer que eu refine alguma sugestão ou gere variações? 😊

> Me gere os arquivos básicos para um projeto Java?

Aqui está a estrutura básica de arquivos para um projeto **Java** (usando **Maven** como gerenciador de dependências), compatível com o **Quarkus** (seu backend) e seguindo boas práticas de organização:

---

### **Estrutura de Arquivos/Diretórios**  
```plaintext
meu-projeto/  
├── pom.xml                          # Configuração Maven (dependências, plugins)  
├── src/  
│   ├── main/  
│   │   ├── java/  
│   │   │   └── com/  
│   │   │       └── seuprojeto/  
│   │   │           ├── config/      # Configurações (ex.: JWT, CORS)  
│   │   │           │   └── AppConfig.java  
│   │   │           ├── controller/  # Endpoints REST  
│   │   │           │   └── ChangeController.java  
│   │   │           ├── model/       # Entidades JPA/Hibernate  
│   │   │           │   ├── Change.java  
│   │   │           │   └── WorkflowStage.java  
│   │   │           ├── repository/  # Repositórios (JPA)  
│   │   │           │   └── ChangeRepository.java  
│   │   │           ├── service/     # Lógica de negócio  
│   │   │           │   └── ChangeService.java  
│   │   │           └── MainApp.java # Classe principal (Quarkus)  
│   │   └── resources/  
│   │       ├── application.properties # Configs do Quarkus (BD, portas)  
│   │       ├── import.sql            # Dados iniciais (opcional)  
│   │       └── META-INF/  
│   │           └── persistence.xml   # Config JPA (se não usar Quarkus automático)  
│   └── test/                        # Testes (JUnit)  
│       └── java/  
│           └── com/seuprojeto/  
│               └── controller/  
│                   └── ChangeControllerTest.java  
└── .gitignore                       # Arquivos ignorados pelo Git  
```

---

### **Conteúdo dos Arquivos Principais**  

#### **1. `pom.xml` (Quarkus + Dependências Básicas)**  
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.seuprojeto</groupId>
    <artifactId>meu-projeto</artifactId>
    <version>1.0.0</version>
    <properties>
        <quarkus.version>3.6.6</quarkus.version>
    </properties>
    <dependencies>
        <!-- Quarkus -->
        <dependency>
            <groupId>io.quarkus</groupId>
            <artifactId>quarkus-resteasy-reactive-jackson</artifactId>
        </dependency>
        <dependency>
            <groupId>io.quarkus</groupId>
            <artifactId>quarkus-hibernate-orm-panache</artifactId>
        </dependency>
        <dependency>
            <groupId>io.quarkus</groupId>
            <artifactId>quarkus-jdbc-postgresql</artifactId>
        </dependency>
    </dependencies>
    <build>
        <plugins>
            <plugin>
                <groupId>io.quarkus</groupId>
                <artifactId>quarkus-maven-plugin</artifactId>
                <version>${quarkus.version}</version>
            </plugin>
        </plugins>
    </build>
</project>
```

#### **2. `Change.java` (Entidade JPA)**  
```java
package com.seuprojeto.model;

import io.quarkus.hibernate.orm.panache.PanacheEntity;
import jakarta.persistence.Entity;

@Entity
public class Change extends PanacheEntity {
    public String title;
    public String description;
    public String status; // "TO_DO", "IN_PROGRESS", etc.
}
```

#### **3. `ChangeController.java` (Endpoint REST)**  
```java
package com.seuprojeto.controller;

import com.seuprojeto.model.Change;
import jakarta.ws.rs.*;
import jakarta.ws.rs.core.Response;
import java.util.List;

@Path("/api/changes")
@Produces("application/json")
@Consumes("application/json")
public class ChangeController {

    @GET
    public List<Change> getAll() {
        return Change.listAll();
    }

    @POST
    public Response create(Change change) {
        change.persist();
        return Response.ok(change).status(201).build();
    }
}
```

#### **4. `application.properties`**  
```properties
# Configuração do Banco de Dados (PostgreSQL exemplo)
quarkus.datasource.db-kind=postgresql
quarkus.datasource.username=seu_user
quarkus.datasource.password=sua_senha
quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/seu_db
quarkus.hibernate-orm.database.generation=update
```

#### **5. `.gitignore`**  
```
/target/
*.class
*.log
*.iml
/.idea/
/.vscode/
```

---

### **Como Executar**  
1. **Compilar e rodar com Quarkus:**  
   ```bash
   ./mvnw quarkus:dev
   ```
   - A API estará em: `http://localhost:8080/api/changes`.

2. **Testar endpoints:**  
   ```bash
   curl -X POST http://localhost:8080/api/changes -H "Content-Type: application/json" -d '{"title":"Mudança 1", "description":"Descrição..."}'
   ```

---

### **Próximos Passos**  
- Adicione **validações** (ex.: Bean Validation).  
- Implemente **testes** com JUnit e RestAssured.  
- Integre com o **frontend Angular** (configurando CORS no Quarkus).  

Quer que eu detalhe algum arquivo específico ou ajuste a estrutura?

> Muito bem!!! Me gere uma classe de testes para esse projeto

Aqui está uma **classe de testes** para o seu projeto usando **JUnit 5** (padrão no Quarkus) e **RESTEasy Reactive** para testar os endpoints da API. Vou incluir testes para o `ChangeController`:

---

### **Classe de Teste: `ChangeControllerTest.java`**
```java
package com.seuprojeto.controller;

import io.quarkus.test.junit.QuarkusTest;
import com.seuprojeto.model.Change;
import io.restassured.http.ContentType;
import org.junit.jupiter.api.*;

import static io.restassured.RestAssured.given;
import static org.hamcrest.CoreMatchers.*;

@QuarkusTest
@TestMethodOrder(MethodOrderer.OrderAnnotation.class) // Para ordenar os testes
public class ChangeControllerTest {

    private static Long changeId; // Armazena o ID criado no teste POST

    @Test
    @Order(1)
    public void testCreateChange() {
        Change change = new Change();
        change.title = "Teste de Mudança";
        change.description = "Descrição do teste";
        change.status = "TO_DO";

        changeId = given()
            .contentType(ContentType.JSON)
            .body(change)
            .when()
            .post("/api/changes")
            .then()
            .statusCode(201)
            .body("title", is("Teste de Mudança"))
            .body("id", notNullValue())
            .extract().path("id");
    }

    @Test
    @Order(2)
    public void testGetAllChanges() {
        given()
            .when()
            .get("/api/changes")
            .then()
            .statusCode(200)
            .body("size()", greaterThanOrEqualTo(1));
    }

    @Test
    @Order(3)
    public void testGetChangeById() {
        given()
            .pathParam("id", changeId)
            .when()
            .get("/api/changes/{id}")
            .then()
            .statusCode(200)
            .body("title", is("Teste de Mudança"));
    }

    @Test
    @Order(4)
    public void testUpdateChangeStatus() {
        given()
            .pathParam("id", changeId)
            .contentType(ContentType.JSON)
            .body("{\"status\": \"IN_PROGRESS\"}")
            .when()
            .patch("/api/changes/{id}")
            .then()
            .statusCode(200)
            .body("status", is("IN_PROGRESS"));
    }

    @Test
    @Order(5)
    public void testDeleteChange() {
        given()
            .pathParam("id", changeId)
            .when()
            .delete("/api/changes/{id}")
            .then()
            .statusCode(204);
    }
}
```

---

### **Dependências Necessárias no `pom.xml`**  
Certifique-se de incluir no seu `pom.xml`:
```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-junit5</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>io.restassured</groupId>
    <artifactId>rest-assured</artifactId>
    <scope>test</scope>
</dependency>
```

---

### **Explicação dos Testes**  
1. **`testCreateChange`**:  
   - Verifica se o POST `/api/changes` cria uma mudança e retorna status `201`.  
   - Armazena o `id` gerado para uso nos testes seguintes.  

2. **`testGetAllChanges`**:  
   - Valida se o GET `/api/changes` retorna uma lista com pelo menos 1 item.  

3. **`testGetChangeById`**:  
   - Testa o GET `/api/changes/{id}` com o ID criado anteriormente.  

4. **`testUpdateChangeStatus`**:  
   - Atualiza o status da mudança via PATCH e verifica a resposta.  

5. **`testDeleteChange`**:  
   - Remove a mudança e verifica o status `204` (No Content).  

---

### **Como Executar os Testes**  
```bash
./mvnw test
```
- O Quarkus iniciará um ambiente de teste em memória (usando H2 ou o banco configurado em `src/test/resources/application.properties`).

---

### **Dicas Extras**  
1. **Banco de Dados de Teste**:  
   Crie um `application.properties` em `src/test/resources` para configurar um banco em memória (ex.: H2):  
   ```properties
   quarkus.datasource.db-kind=h2
   quarkus.datasource.jdbc.url=jdbc:h2:mem:testdb
   quarkus.hibernate-orm.database.generation=drop-and-create
   ```

2. **Testes de Integração**:  
   Para testes mais complexos (ex.: autenticação), use `@TestHTTPResource` do Quarkus para injetar URLs.  

Quer que eu adicione testes para outras classes (ex.: `ChangeService`)?

> Fiz essas alterações no código gerado, pois não estava funcionando.
>
> 1. Mudança de pacote `com.seuprojeto` para `io.vepo.morphoboard`
> 2. Distribuição das classes nos pacotes por dominio e não por funcionalidade
> 3. Correção de import errado. O método `greaterThanOrEqualTo` fazia parte da classe `org.hamcrest.Matchers` e não `org.hamcrest.CoreMatchers`.
> 4. Adiciona `io.quarkus:quarkus-rest-jackson` como dependência.
> 5. Adiciona `@Transactional` ao método `ChangeController.create`
> 6. Substitui `"application/json"` por `MediaType.APPLICATION_JSON`
> 7. Comentando testes que não foram implementados.
> 
> Agora preciso que me gere o projeto Angular e que a build dele seja feita usando o maven, dentro do projeto do Quarkus. Os arquivos de front, devem ser distribuídos pelo backend.

Ótimo! Vamos configurar o **projeto Angular integrado ao Quarkus**, com build via Maven e distribuição dos arquivos frontend pelo backend. Segue o passo a passo:

---

### **1. Estrutura do Projeto Final**  
```plaintext
morphoboard/
├── pom.xml                          # Configuração Maven (Quarkus + Angular)
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── io/vepo/morphoboard/
│   │   │       ├── change/          # Domínio "Change"
│   │   │       │   ├── Change.java
│   │   │       │   ├── ChangeController.java
│   │   │       │   └── ChangeService.java
│   │   │       └── MainApp.java     # Classe principal
│   │   ├── resources/
│   │   │   ├── META-INF/resources/  # Arquivos Angular serão copiados aqui!
│   │   │   └── application.properties
│   │   └── angular/                # Pasta do projeto Angular (frontend)
│   │       ├── src/                 # Código Angular
│   │       ├── angular.json         # Config Angular
│   │       └── package.json
│   └── test/                        # Testes
└── .gitignore
```

---

### **2. Configuração do Maven (`pom.xml`)**  
Adicione estes plugins para **build integrado** (Angular + Quarkus):

```xml
<build>
    <plugins>
        <!-- Plugin do Quarkus -->
        <plugin>
            <groupId>io.quarkus</groupId>
            <artifactId>quarkus-maven-plugin</artifactId>
            <version>${quarkus.version}</version>
        </plugin>

        <!-- Plugin para build do Angular -->
        <plugin>
            <groupId>com.github.eirslett</groupId>
            <artifactId>frontend-maven-plugin</artifactId>
            <version>1.12.1</version>
            <executions>
                <execution>
                    <id>install-node-and-npm</id>
                    <goals>
                        <goal>install-node-and-npm</goal>
                    </goals>
                    <configuration>
                        <nodeVersion>18.16.0</nodeVersion>
                    </configuration>
                </execution>
                <execution>
                    <id>npm-install</id>
                    <goals>
                        <goal>npm</goal>
                    </goals>
                    <configuration>
                        <arguments>install</arguments>
                    </configuration>
                </execution>
                <execution>
                    <id>npm-build</id>
                    <goals>
                        <goal>npm</goal>
                    </goals>
                    <configuration>
                        <arguments>run build</arguments>
                    </configuration>
                </execution>
            </executions>
        </plugin>

        <!-- Copia os arquivos do Angular para /META-INF/resources -->
        <plugin>
            <artifactId>maven-resources-plugin</artifactId>
            <executions>
                <execution>
                    <id>copy-angular-build</id>
                    <phase>compile</phase>
                    <goals>
                        <goal>copy-resources</goal>
                    </goals>
                    <configuration>
                        <outputDirectory>${project.build.outputDirectory}/META-INF/resources</outputDirectory>
                        <resources>
                            <resource>
                                <directory>${project.basedir}/src/main/angular/dist/morphoboard</directory>
                            </resource>
                        </resources>
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

---

### **3. Setup do Projeto Angular**  
Execute no terminal (dentro da pasta `src/main/angular`):

```bash
ng new morphoboard --style=scss --routing=true
cd morphoboard
```

#### **Arquivos Chave do Angular**:
- `src/main/angular/angular.json` (ajuste o `outputPath`):  
  ```json
  "outputPath": "../../../target/classes/META-INF/resources",
  "baseHref": "/",
  ```
- `src/main/angular/src/app/app.module.ts` (exemplo básico):  
  ```typescript
  import { HttpClientModule } from '@angular/common/http';

  @NgModule({
    imports: [HttpClientModule] // Para chamadas à API Quarkus
  })
  ```

---

### **4. Configuração do Proxy (Angular → Quarkus)**  
Crie `src/main/angular/proxy.conf.json` para evitar problemas de CORS:  
```json
{
  "/api": {
    "target": "http://localhost:8080",
    "secure": false
  }
}
```

No `angular.json`, adicione:  
```json
"serve": {
  "options": {
    "proxyConfig": "proxy.conf.json"
  }
}
```

---

### **5. Build e Execução**  
- **Para desenvolvimento**:  
  ```bash
  # Terminal 1 (Backend):
  ./mvnw quarkus:dev

  # Terminal 2 (Frontend):
  cd src/main/angular/morphoboard
  ng serve
  ```
  - Acesse: `http://localhost:4200` (front) e `http://localhost:8080/api/changes` (back).

- **Para produção (build integrado)**:  
  ```bash
  ./mvnw clean install
  java -jar target/quarkus-app/quarkus-run.jar
  ```
  - O frontend estará em: `http://localhost:8080`.

---

### **6. Exemplo de Componente Angular**  
`src/main/angular/src/app/app.component.ts`:  
```typescript
import { HttpClient } from '@angular/common/http';

export class AppComponent {
  changes: any[] = [];

  constructor(private http: HttpClient) {
    this.http.get('/api/changes').subscribe((data: any) => {
      this.changes = data;
    });
  }
}
```

---

### **7. Ajustes Finais**  
- **CORS no Quarkus**:  
  Em `application.properties`:  
  ```properties
  quarkus.http.cors=true
  quarkus.http.cors.origins=http://localhost:4200
  ```

- **GitIgnore**:  
  Adicione em `.gitignore`:  
  ```plaintext
  /src/main/angular/node_modules/
  /src/main/angular/dist/
  ```

---

### **Pronto!**  
Agora seu projeto:  
1. Compila o Angular com Maven.  
2. Distribui os arquivos frontend pelo Quarkus.  
3. Roda em um único servidor (porta 8080) em produção.  

Quer ajustar algo ou detalhar uma parte específica?
