# Fundamentos da Segurança da Informação

Guia resumido com conceitos essenciais, princípios e boas práticas de segurança.

##  1. Fundamentos
A **Segurança da Informação (SI)** é o conjunto de medidas, políticas e tecnologias usadas para proteger dados e sistemas contra acessos não autorizados, perdas, alterações ou indisponibilidade.

* **Ativo:** Tudo que tem valor (dados, servidores, pessoas, processos).
* **Ameaça:** Qualquer evento capaz de causar dano (malware, phishing, erro humano).
* **Vulnerabilidade:** Fraqueza que pode ser explorada por uma ameaça.
* **Risco:** Probabilidade de uma ameaça explorar uma vulnerabilidade e gerar impacto.

##  2. Princípios de Segurança (Tríade CID + Extensões)
* **Confidencialidade:** Garantir que a informação seja acessada apenas por pessoas autorizadas.
* **Integridade:** Assegurar que os dados não sejam alterados de forma indevida ou acidental.
* **Disponibilidade:** Manter sistemas e dados acessíveis sempre que necessários.
* **Autenticidade:** Confirmar a verdadeira identidade de quem envia ou acessa a informação.
* **Não Repúdio (Irretratabilidade):** Impedir que o autor negue uma ação realizada.

##  3. Boas Práticas Essenciais

### Controle de Acesso e Identidade
- Utilize **autenticação multifator (MFA)** em todas as contas críticas.
- Adote senhas fortes e únicas com um **gerenciador de senhas**.
- Aplique o **Princípio do Menor Privilégio** (conceda apenas o acesso estritamente necessário).

### Proteção de Sistemas e Dados
- Mantenha sistemas operacionais, navegadores e softwares sempre **atualizados**.
- Utilize **criptografia** para dados em trânsito (HTTPS/TLS) e em repouso.
- Realize **backups regulares** seguindo a regra **3-2-1** (3 cópias, 2 mídias distintas, 1 fora do local).

### Cultura e Prevenção
- Desconfie de links, anexos e solicitações urgentes (**engenharia social / phishing**).
- Separe ambientes de uso pessoal e corporativo.
- Registre e monitore logs para detectar comportamentos anômalos rapidamente.
