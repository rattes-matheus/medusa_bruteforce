# Autenticação em formulários web

[Voltar ao README](../README.md) · [Seguir para SMB](05-smb.md)

## Etapa 05 — Autenticação em formulários web

**Objetivo.** Estudar a resposta de um formulário de autenticação a uma tentativa de login e os critérios para validar o resultado em uma aplicação web.

**Ferramentas.** DVWA (*Damn Vulnerable Web Application*), navegador e Medusa 2.3.

O DVWA é uma aplicação intencionalmente vulnerável para ensino de segurança web. A atividade reuniu a resposta exibida pelo formulário e o registro de uma avaliação HTTP no Medusa. Para confirmar autenticação web, é preciso observar um efeito verificável de sessão autenticada, como o acesso a uma página restrita.

<img src="../images/05-dvwa-form.png" alt="Página do DVWA por HTTP com a mensagem Login failed" width="740">

<img src="../images/06-madusa-dvwa.png" alt="Saída do Medusa para HTTP " width="740">

**Resultado observado.** O navegador mostra a página em HTTP com a mensagem `Login failed`. O registro do Medusa contém avisos de método inválido e um indicador `SUCCESS`. O destino mostrado nessa saída difere do endereço da página capturada no navegador. O conjunto comprova uma falha de login no navegador e deixa a autenticação no DVWA sem confirmação.
