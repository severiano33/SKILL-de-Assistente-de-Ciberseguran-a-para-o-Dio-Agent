# 🛡️ Projeto: Criação de uma Nova SKILL no DIO Agent (`cybersecurity-assistant`)

Este repositório documenta o passo a passo para configurar o **DIO Agent**, realizar a análise de vulnerabilidades em código Python utilizando o **Hermes Agent** e criar uma nova habilidade (**Skill**) personalizada de Cibersegurança com o **Google Antigravity**.

---

## 📋 Pré-requisitos e Ferramentas Utilizadas

* [Visual Studio Code (VS Code)](https://code.visualstudio.com/)
* [DIO Agent](https://github.com/digitalinnovationone/dio-agent)
* [Hermes Agent](https://hermes-agent.nousresearch.com/docs)
* [Google Antigravity](https://antigravity.google/docs)

---

## 🚀 Parte 1: Configuração Inicial e Análise de Vulnerabilidades

### Passo 1: Baixar o DIO Agent
Acesse o repositório oficial do DIO Agent no GitHub e faça o download do projeto (você pode clonar via Git ou clicar em **Code > Download ZIP**):
🔗 https://github.com/digitalinnovationone/dio-agent

![Download do DIO Agent no GitHub](assets/01-download-dio-agent.png)

### Passo 2: Abrir o projeto no VS Code
Extraia o arquivo baixado (caso tenha feito o download em ZIP). No VS Code, vá em **File > Open Folder** e selecione a pasta `dio-agent-main`.

![Abrindo a pasta dio-agent-main no VS Code](assets/03-vscode-explorer.png)

### Passo 3: Instalar o Hermes Agent
Acesse a documentação oficial do [Hermes Agent](https://hermes-agent.nousresearch.com/docs) para verificar o comando de instalação para o seu sistema operacional.

![Comando de instalação do Hermes para Windows](assets/02-hermes-docs.png)

No VS Code, abra um novo terminal (**Terminal > New Terminal**) usando o PowerShell, cole o comando abaixo e pressione **Enter**:

```powershell
iex (irm https://hermesagent.com/install.ps1)
```

![Instalando o Hermes pelo terminal do VS Code](assets/02-hermes-install.png)

### Passo 4: Iniciar o Hermes Agent
Após a conclusão da instalação, digite o comando abaixo no terminal (certificando-se de estar dentro da pasta `dio-agent-main`) e pressione **Enter**:

```powershell
hermes
```

![Iniciando o comando hermes](assets/04-hermes-start.png)

![Tela inicial do Hermes Agent](assets/04-hermes-banner.png)

### Passo 5: Criar o arquivo `app.py` para teste
Dentro da pasta `agent/`, crie um arquivo chamado `app.py` contendo um código Python vulnerável (neste exemplo, uma função de login sujeita a *SQL Injection*) para que o agente possa analisá-lo:

```python
import sqlite3

def fazer_login(usuario, senha):
    conexao = sqlite3.connect('banco_de_dados.db')
    cursor = conexao.cursor()

    query = f"SELECT * FROM usuarios WHERE username = '{usuario}' AND password = '{senha}'"

    cursor.execute(query)
    resultado = cursor.fetchone()
    conexao.close()

    if resultado:
        return "Acesso Permitido!"
    else:
        return "Acesso Negado."
```

![Criação do arquivo app.py](assets/05-app-py-vulneravel.png)

### Passo 6: Solicitar a análise de vulnerabilidades
No terminal onde o agente está em execução, envie o seguinte prompt:

> *Atue como um especialista em AppSec, acesse o arquivo app.py que está nessa pasta e encontre as falhas, explique a exploração, cite a técnica do MITRE ATT&CK e reescreva o código.*

![Prompt enviado ao agente](assets/06-prompt-appsec.png)

O agente identificará a falha de **SQL Injection**, relacionará à técnica **T1190 (Exploit Public-Facing Application)** do MITRE ATT&CK e sugerirá uma versão segura do código:

![Resposta do agente com a análise](assets/06-resposta-agente.png)

### Passo 7: Aplicar a correção sugerida
Substitua o conteúdo do arquivo `app.py` pelo novo código sugerido pelo agente, que utiliza consultas parametrizadas (`?`) e tratamento com `try/finally`:

```python
import sqlite3

BANCO_DE_DADOS = "banco_de_dados.db"

def fazer_login(usuario, senha):
    conexao = sqlite3.connect(BANCO_DE_DADOS)
    try:
        resultado = conexao.execute(
            "SELECT 1 FROM usuarios WHERE username = ? AND password = ? LIMIT 1",
            (usuario, senha),
        ).fetchone()
    finally:
        conexao.close()

    if resultado:
        return "Acesso Permitido!"
    return "Acesso Negado."
```

![Código corrigido no app.py](assets/07-app-py-corrigido.png)

### Passo 8: Validar a correção com o agente
Peça ao agente para realizar uma nova análise e confirmar se a vulnerabilidade foi mitigada:

> *O código foi corrigido, faça uma nova análise para confirmar se o SQL Injection foi mitigado.*

![Prompt de revalidação](assets/08-prompt-revalidacao.png)

O agente confirmará que a injeção de SQL foi mitigada no ponto analisado e reforçará a recomendação de utilizar *hashes* de senha (como Argon2id ou bcrypt) em vez de texto puro:

![Resposta confirmando a mitigação](assets/08-resposta-confirmacao.png)

---

## 🛠️ Parte 2: Criando uma Nova SKILL com o Google Antigravity

Nesta segunda etapa, utilizamos o [Google Antigravity](https://antigravity.google/docs) para criar uma habilidade customizada, adicionar uma base de conhecimento e ajustar a persona do agente.

### 1. Criar a estrutura da Skill
Dentro da pasta `skills/`, crie um novo diretório chamado `cybersecurity-assistant`. Dentro dele, crie dois arquivos:
* `README.md`
* `SKILL.md`

![Estrutura de pastas da nova skill](assets/09-estrutura-skill.png)

### 2. Documentar o propósito (`README.md`)
No arquivo `skills/cybersecurity-assistant/README.md`, adicione uma explicação resumida sobre o propósito da skill, seus objetivos e etapas:

![Conteúdo do README.md da skill](assets/10-skill-readme.png)

### 3. Definir o comportamento (`SKILL.md`)
No arquivo `skills/cybersecurity-assistant/SKILL.md`, detalhe as regras, o comportamento esperado do agente e em quais cenários essa habilidade deve ser acionada:

![Conteúdo do SKILL.md](assets/11-skill-md.png)

### 4. Adicionar Base de Conhecimento (`security-basics.md`)
Na pasta `agent/knowledge/`, crie o arquivo `security-basics.md` (atenção para não deixar espaços antes do `.md`). Ele servirá como material de consulta para o agente:

![Arquivo security-basics.md na pasta knowledge](assets/12-knowledge-folder.png)

Nele, inclua os fundamentos de Segurança da Informação, a Tríade CID e boas práticas essenciais:

![Conteúdo do security-basics.md](assets/13-security-basics-content.png)

### 5. Atualizar a Persona (`persona.md`)
Abra o arquivo `agent/persona.md` e adicione ao final do texto as diretrizes de especialização em segurança:

```markdown
# Especialização em Segurança

Além de mentor educacional, o agente possui conhecimento básico em Segurança da Informação.

Quando identificar perguntas relacionadas a segurança:
- assume postura de mentor;
- explica conceitos;
- faz perguntas antes de responder;
- orienta boas práticas defensivas.

O objetivo é formar profissionais capazes de pensar como analistas de segurança.
```

![Atualização do arquivo persona.md](assets/14-persona-md.png)

### 6. Registrar a Skill no `AGENTS.md`
Abra o arquivo `AGENTS.md` na raiz do projeto e, na seção **Skills**, adicione a referência para a nova habilidade:

```markdown
# security SKILL
O agente possui habilidades relacionadas à segurança:
- `skills/cybersecurity-assistant/SKILL.md`

Utilize essa habilidade quando o usuário perguntar sobre:
- vulnerabilidades;
- riscos;
- falhas de segurança;
- boas práticas;
- análise defensiva.
```

![Atualização do arquivo AGENTS.md](assets/15-agents-md.png)

---

## 🧪 Testando a Nova Skill

Para testar se a nova habilidade está funcionando corretamente, faça a seguinte pergunta ao agente:

> *Quero analisar uma vulnerabilidade. Tenho um servidor Ubuntu exposto na internet e não sei por onde começar.*

![Pergunta de teste ao agente](assets/16-teste-pergunta.png)

O agente assume a postura de mentor e faz uma pergunta inicial para entender o contexto (se é um incidente ou prevenção):

![Primeira resposta do agente](assets/17-teste-resposta-1.png)

Ao responder que o objetivo é prevenção, o agente explica o conceito de forma didática usando analogias e verifica o nível técnico do usuário:

![Segunda interação com o agente](assets/18-teste-resposta-2.png)

Por fim, o agente guia o usuário passo a passo (como conferir o *Firewall*), utilizando exemplos lúdicos exatamente como definido no arquivo `SKILL.md`:

![Terceira interação com exemplos lúdicos](assets/19-teste-resposta-3.png)

---

## 💡 Observações e Lições Aprendidas

* **Diretório de execução:** O *harness* escolhido (seja o **Hermes** ou o **Google Antigravity**) deve ser executado **dentro da pasta raiz do DIO Agent** (`dio-agent-main`).
* **Atenção aos caminhos no `AGENTS.md`:** Ao registrar uma nova skill, certifique-se de que o nome e o caminho do arquivo estão escritos exatamente iguais aos da pasta (`skills/cybersecurity-assistant/SKILL.md`). Caso contrário, o agente não conseguirá localizá-la (um erro enfrentado durante este experimento).
* **Alternância de ferramentas (Cota Free):** Se a sua cota gratuita acabar ao usar um dos *harnesses* recomendados, você pode continuar o projeto utilizando outro sem perder seu progresso.
* **Melhoria contínua com a própria IA:** Caso o agente não se comporte exatamente como o esperado, você pode pedir a ele mesmo para sugerir melhorias no `SKILL.md` ou na `persona.md` para atingir o objetivo desejado.
