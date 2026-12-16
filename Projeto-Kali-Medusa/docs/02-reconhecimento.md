# Reconhecimento de serviços

[Voltar ao README](../README.md) · [Seguir para FTP](03-ftp.md)

## Etapa 03 — Reconhecimento de serviços

**Objetivo.** Identificar serviços disponíveis na máquina de laboratório e orientar a análise da sua superfície de exposição.

**Ferramentas.** Kali Linux, Metasploitable 2 e Nmap.

O reconhecimento relacionou portas consultadas aos serviços e versões que o Nmap conseguiu identificar. Esse inventário ajuda a priorizar a revisão de serviços legados, de interfaces de autenticação e de permissões.

<img src="../images/02-nmap.png" alt="Saída do Nmap com cinco portas TCP abertas e os serviços identificados" width="740">

| Porta | Serviço identificado | Versão ou família indicada pelo Nmap |
| --- | --- | --- |
| 21/TCP | FTP | vsftpd 2.3.4 |
| 22/TCP | SSH | OpenSSH 4.7p1 |
| 80/TCP | HTTP | Apache httpd 2.2.8 |
| 139/TCP | NetBIOS/SMB | Samba 3.x–4.x |
| 445/TCP | SMB | Samba 3.x–4.x |

**Resultado observado.** As cinco portas consultadas apareceram abertas. FTP, HTTP e SMB seguiram para as etapas de análise. SSH ficou registrado no inventário. As versões da tabela são identificações reportadas pelo Nmap, e a captura cobre apenas as portas consultadas.
