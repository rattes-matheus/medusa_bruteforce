# Enumeração SMB e segurança de credenciais

[Voltar ao README](../README.md) · [Seguir para análise dos resultados](../README.md#etapa-08--análise-dos-resultados)

## Etapa 06 — Enumeração SMB

**Objetivo.** Identificar quais informações e quais tipos de compartilhamento o serviço SMB expunha no laboratório.

**Ferramentas.** Enum4linux, SMBClient (`smbclient`) e Samba no Metasploitable 2.

SMB (*Server Message Block*) é um protocolo de compartilhamento de arquivos e outros recursos de rede. A enumeração ajuda a levantar contas, grupos e compartilhamentos visíveis a um cliente. A exposição desses dados pode revelar como o ambiente está organizado e orientar a revisão de permissões.

<img src="../images/07-enum4linux-result.png" alt="Enum4linux distinguindo contas locais e grupos, com identificadores ocultados" width="740">

<img src="../images/09-login-smb.png" alt="SMBClient mostrando tipos de compartilhamento e uma reconexão SMB1 para listar o grupo de trabalho" width="740">

**Resultado observado.** A enumeração retornou contas e grupos. O cliente SMB listou compartilhamentos dos tipos disco e IPC e registrou uma reconexão com SMB1 para consultar o grupo de trabalho. A listagem estabelece a visibilidade dos recursos. As permissões de leitura e escrita sobre o conteúdo ficaram fora do registro.

## Etapa 07 — Password spraying

**Objetivo.** Entender o risco de senhas previsíveis usadas em várias contas e interpretar o registro de autenticação SMB.

**Ferramentas.** Medusa 2.3 e serviço SMB/Samba.

No *password spraying*, uma mesma senha comum ou um pequeno conjunto de senhas comuns é associado a tentativas em diversas contas. Na força bruta tradicional, muitas senhas são testadas contra uma mesma conta. A reutilização de uma credencial entre serviços amplia o impacto potencial quando ela é aceita em mais de um ponto de acesso. [Microsoft Learn — Proteção contra senhas fracas](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-password-ban-bad)

<img src="../images/08-password-spraying.png" alt="Medusa mostrando tentativas SMB e um registro de sucesso de autenticação com dados sensíveis ocultados" width="740">

**Resultado observado.** O Medusa indicou que a mesma credencial observada no FTP também foi aceita no SMB e sinalizou acesso permitido a um recurso administrativo. As tentativas aparecem agrupadas por conta no registro original, de modo que a ordem característica de *password spraying* ficou sem confirmação. A evidência de acesso se limita ao indicador da ferramenta.
