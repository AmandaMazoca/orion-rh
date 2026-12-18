# Órion — Agente de RH | Portfólio de IA & Automação

Página de apresentação e portfólio interativo desenvolvido por **Amanda Mazoca**, com demonstração ao vivo do **Projeto Órion** — um agente de RH construído para otimizar a triagem, o atendimento interno e o controle de demandas de colaboradores.

🔗 **Acesse a página ao vivo:** [Clique aqui para ver o projeto](https://AmandaMazoca.github.io/orion-rh/)

## Sobre o Projeto Órion
O **Órion** é uma arquitetura de automação criada no **n8n** que organiza o fluxo de dúvidas e solicitações de RH de ponta a ponta:

1. **Entrada estruturada (`On form submission`):** o colaborador envia a solicitação por um formulário.
2. **Triagem em 4 vias (`Switch`):**
   - **Reclamações:** encaminhadas diretamente para o **Chefe do RH** no Slack (sem passar pela IA, garantindo sigilo e tratamento humano).
   - **Outros:** direcionados ao canal **RH Geral** no Slack.
   - **Políticas Internas e Dúvidas gerais:** enviadas para análise do agente **Orion - Assistente** (Google Gemini).
3. **Dupla validação (`If`):** decide entre **resposta automática** via Gmail (`false`) ou **escalonamento ao RH** por e-mail + alerta no Slack (`true`).
4. **Controle e análise (`Edit Fields` + `Planilha de Controle`):** padroniza os campos e registra todas as interações em planilha para monitorar volume e identificar áreas com maior recorrência de dúvidas.

> **Arquitetura adaptável:** neste protótipo foram utilizados *Google Gemini, Slack, Gmail e Google Sheets*, mas a lógica do fluxo pode ser facilmente adaptada para outros ecossistemas corporativos (como **Microsoft Teams, Outlook, Excel ou SharePoint**).

## Sobre Mim
Profissional em transição de carreira para **Inteligência Artificial e Automação de Processos**, com disponibilidade imediata.
- **Automação & IA:** n8n, LLMs, Prompt Engineering, integração via APIs e Python.
- **Base em Dados & Processos:** experiência com **manejamento de dados financeiros** (*Fina Ideia Papelaria Afetiva*) e **alto controle de informações e conferência documental** (*Prefeitura de Carapicuíba*).
- **Idiomas:** Inglês **C1** geral no EF SET (leitura/escrita técnica avançada; B1 em conversação).

## Contato
- **WhatsApp:** [Chamar no WhatsApp](https://wa.me/5511978547414)
- **LinkedIn:** [Seu LinkedIn](https://www.linkedin.com/in/amanda-mazoca-sanches-038489173/)
- **E-mail:** [amandamazoca@gmail.com](mailto:amandamazoca@gmail.com)
