# Auditoria de autenticação FTP

[Voltar ao README](../README.md) · [Seguir para DVWA](04-dvwa.md)

## Etapa 04 — Auditoria de autenticação FTP

**Objetivo.** Avaliar se o serviço FTP do laboratório aceitava uma credencial fraca e verificar o resultado na resposta do próprio servidor.

**Ferramentas.** Medusa 2.3, cliente FTP e servidor vsftpd no Metasploitable 2.

A atividade comparou o registro da auditoria de autenticação com uma sessão independente no cliente FTP. Credenciais previsíveis aumentam o risco de acesso indevido aos recursos que a conta pode usar. O FTP convencional também transmite as credenciais sem criptografia no canal de controle. [IETF — Considerações de segurança do FTP](https://www.rfc-editor.org/rfc/rfc2577.html)

<img src="../images/03-medusa-ftp.png" alt="Primeiro registro de aceitação de uma credencial pelo módulo FTP do Medusa" width="740">


<img src="../images/04-ftp-login.png" alt="Resposta do servidor FTP com código 230 e mensagem de login bem-sucedido" width="362">

**Resultado observado.** As duas capturas do Medusa sinalizam a aceitação da mesma credencial. Em uma sessão separada, o servidor identificou-se como vsFTPd 2.3.4 e retornou `230 Login successful`. As evidências documentam o login. A leitura, a transferência e a alteração de arquivos ficaram fora do registro.
