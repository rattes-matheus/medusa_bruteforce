# Projeto Kali Medusa

![Kali Linux](images/badges/kali-linux.svg)
![Medusa 2.3](images/badges/medusa.svg)
![Oracle VirtualBox](images/badges/virtualbox.svg)
![Zorin OS](images/badges/zorin-os.svg)

Meu primeiro projeto prático de cibersegurança, desenvolvido no Bootcamp **Santander – Cibersegurança do Zero à Prática**, da DIO, como parte do desafio **Criando um Ataque de Brute Force de Senhas com Medusa e Kali Linux**.

O projeto documenta a identificação de serviços e a avaliação de mecanismos de autenticação em uma máquina propositalmente vulnerável. Todas as atividades práticas foram realizadas em um laboratório virtual autorizado e controlado.

## Sumário

- [Objetivos](#objetivos)
- [Tecnologias e ferramentas](#tecnologias-e-ferramentas)
- [Ambiente e topologia](#ambiente-e-topologia)
- [Etapas do laboratório](#etapas-do-laboratório)
  - [Etapa 01 — Preparação do ambiente](#etapa-01--preparação-do-ambiente)
  - [Etapa 02 — Verificação da conectividade](#etapa-02--verificação-da-conectividade)
  - [Etapa 03 — Reconhecimento de serviços](#etapa-03--reconhecimento-de-serviços)
  - [Etapa 04 — Auditoria de autenticação FTP](#etapa-04--auditoria-de-autenticação-ftp)
  - [Etapa 05 — Autenticação em formulários web](#etapa-05--autenticação-em-formulários-web)
  - [Etapa 06 — Enumeração SMB](#etapa-06--enumeração-smb)
  - [Etapa 07 — Password spraying](#etapa-07--password-spraying)
  - [Etapa 08 — Análise dos resultados](#etapa-08--análise-dos-resultados)
- [Prevenção e mitigação](#prevenção-e-mitigação)
- [Conhecimentos adquiridos](#conhecimentos-adquiridos)
- [Conclusão](#conclusão)
- [Referências](#referências)
- [Autor](#autor)

## Objetivos

- Montar um ambiente virtual e verificar a comunicação entre as máquinas.
- Identificar serviços expostos e estudar a autenticação em FTP, HTTP e SMB.
- Interpretar os resultados com base nas capturas e relacionar os riscos a controles defensivos.

## Tecnologias e ferramentas

| Tecnologia | Finalidade | Registro no projeto |
| --- | --- | --- |
| Zorin OS | Sistema operacional hospedeiro. | Ambiente informado pelo autor. |
| Oracle VirtualBox | Hospedagem das duas máquinas virtuais e configuração da rede Host-only. | Ambiente informado pelo autor. O [reconhecimento](#etapa-03--reconhecimento-de-serviços) identificou uma interface de rede virtual da Oracle. |
| Kali Linux | Estação de trabalho para as atividades de auditoria. | [Terminal e conectividade](#etapa-02--verificação-da-conectividade). |
| Metasploitable 2 | Máquina virtual propositalmente vulnerável que hospeda os serviços estudados. | [Identificação do ambiente e dos serviços](#etapa-06--enumeração-smb). |
| Medusa 2.3 | Ferramenta de auditoria de autenticação usada nos estudos de FTP, HTTP e SMB. | [FTP](#etapa-04--auditoria-de-autenticação-ftp), [DVWA](#etapa-05--autenticação-em-formulários-web) e [SMB](#etapa-06--enumeração-smb). |
| Nmap | Identificação de portas abertas e serviços de rede. | [Reconhecimento](#etapa-03--reconhecimento-de-serviços). |
| DVWA | Aplicação web intencionalmente vulnerável para estudar segurança de aplicações. | [Formulário de login](#etapa-05--autenticação-em-formulários-web). |
| Enum4linux | Consulta de informações expostas por serviços SMB/Samba. | [Enumeração de contas e grupos](#etapa-06--enumeração-smb). |
| SMBClient (`smbclient`) | Cliente SMB usado para listar compartilhamentos. | [Listagem de compartilhamentos](#etapa-06--enumeração-smb). |
| FTP e cliente FTP | Protocolo de transferência de arquivos e cliente usado para conferir a resposta do servidor ao login. | [Confirmação do login](#etapa-04--auditoria-de-autenticação-ftp). |
| Git e GitHub | Versionamento local e publicação do relatório de portfólio. | Ferramentas previstas para a entrega do repositório. |

## Ambiente e topologia

O Oracle VirtualBox foi executado sobre o **Zorin OS**. As duas VMs, **Kali Linux** e **Metasploitable 2**, foram configuradas na mesma rede **Host-only**. Esse modo cria uma interface virtual no hospedeiro e permite comunicação entre ele e as VMs conectadas à rede, sem exposição direta à rede externa por essa interface. [Manual do Oracle VirtualBox](https://docs.oracle.com/en/virtualization/virtualbox/7.1/user/networkingdetails.html)

```mermaid
flowchart TB
    subgraph HOST["Hospedeiro Zorin OS"]
        subgraph VBOX["Oracle VirtualBox"]
            REDE["Rede virtual Host-only"]
            KALI["Kali Linux<br/>Estação de auditoria"]
            META["Metasploitable 2<br/>FTP, DVWA e SMB"]
            KALI --- REDE
            REDE --- META
        end
        INTERFACE["Interface virtual do hospedeiro"] --- REDE
    end
```

### Etapa 01 — Preparação do ambiente

**Objetivo.** Montar um laboratório virtual controlado para estudar serviços e autenticação.

**Ferramentas.**  Oracle VirtualBox, Kali Linux e Metasploitable 2.

No VirtualBox, foram preparadas duas máquinas virtuais com papéis distintos. O Kali foi usado como estação de auditoria e o Metasploitable 2 como servidor intencionalmente vulnerável. As interfaces virtuais das VMs foram configuradas na mesma rede Host-only, conforme a [topologia do projeto](#ambiente-e-topologia).

**Resultado e evidência.** A instalação e a configuração dos adaptadores foram informadas pelo autor. O registro visual começa na etapa seguinte, com o ambiente em funcionamento e as VMs se comunicando.

### Etapa 02 — Verificação da conectividade

**Objetivo.** Verificar se o Kali conseguia alcançar o Metasploitable 2 antes de avaliar seus serviços.

**Ferramentas.** Kali Linux, Metasploitable 2 e utilitário de diagnóstico ICMP.

O teste de conectividade verifica se o destino responde no nível de rede. Uma resposta ICMP estabelece que havia comunicação entre os sistemas naquele momento. A disponibilidade das aplicações foi avaliada no reconhecimento de serviços.

<img src="images/01-ping.png" alt="Respostas ICMP consecutivas recebidas no Kali" width="740">

**Resultado observado.** O terminal do Kali recebeu respostas consecutivas do destino. Esse resultado sustentou a continuidade do laboratório dentro da rede virtual.

### Etapa 03 — Reconhecimento de serviços

**Objetivo.** Identificar serviços disponíveis na máquina de laboratório e orientar a análise da sua superfície de exposição.

**Ferramentas.** Kali Linux, Metasploitable 2 e Nmap.

O reconhecimento relacionou portas consultadas aos serviços e versões que o Nmap conseguiu identificar. Esse inventário ajuda a priorizar a revisão de serviços legados, de interfaces de autenticação e de permissões.

| Porta | Serviço identificado | Versão ou família indicada pelo Nmap |
| --- | --- | --- |
| 21/TCP | FTP | vsftpd 2.3.4 |
| 22/TCP | SSH | OpenSSH 4.7p1 |
| 80/TCP | HTTP | Apache httpd 2.2.8 |
| 139/TCP | NetBIOS/SMB | Samba 3.x–4.x |
| 445/TCP | SMB | Samba 3.x–4.x |

<img src="images/02-nmap.png" alt="">

**Resultado observado.** As cinco portas consultadas apareceram abertas. FTP, HTTP e SMB seguiram para as etapas de análise. SSH ficou registrado no inventário. 

### Etapa 04 — Auditoria de autenticação FTP

**Objetivo.** Avaliar se o serviço FTP do laboratório aceitava uma credencial fraca e verificar o resultado na resposta do próprio servidor.

**Ferramentas.** Medusa 2.3, cliente FTP e servidor vsftpd no Metasploitable 2.

Usando comandos do medusa, foi utilizado uma wordlist para testar usuários e senhas comuns para acessar o ftp.

<img src="images/03-medusa-ftp-ping.png" alt="">

**Resultado observado.** As duas capturas do Medusa sinalizam a aceitação da mesma credencial. Em uma sessão separada, o servidor identificou-se como vsFTPd 2.3.4 e retornou `230 Login successful`. 

<img src="images/04-ftp-login.png" alt="">


### Etapa 05 — Autenticação em formulários web

**Objetivo.** Estudar a resposta de um formulário de autenticação a uma tentativa de login e os critérios para validar o resultado em uma aplicação web.

**Ferramentas.** DVWA (*Damn Vulnerable Web Application*), navegador e Medusa 2.3.

<img src="images/05-dvwa-form.png" alt="">

O DVWA é uma aplicação intencionalmente vulnerável para ensino de segurança web. A atividade reuniu a resposta exibida pelo formulário e o registro de uma avaliação HTTP no Medusa. Para confirmar autenticação web, é preciso observar um efeito verificável de sessão autenticada, como o acesso a uma página restrita.

Com o medusa, foi testado senhas e usuários comuns nos campos de USER e PASS do formulário.

<img src="images/06-medusa-dvwa.png" alt="">

**Resultado observado.** O medusa encontrou uma combinação bem sucedida, e o acesso ao dvwa foi concedido

### Etapa 06 — Enumeração SMB

**Objetivo.** Identificar quais informações e quais tipos de compartilhamento o serviço SMB expunha no laboratório.

**Ferramentas.** Enum4linux, SMBClient (`smbclient`) e Samba no Metasploitable 2.

SMB (*Server Message Block*) é um protocolo de compartilhamento de arquivos e outros recursos de rede. A enumeração ajuda a levantar contas, grupos e compartilhamentos visíveis a um cliente. A exposição desses dados pode revelar como o ambiente está organizado e orientar a revisão de permissões.

<img src="images/07-enum4linux-result.png" alt="">

**Resultado observado.** A enumeração retornou contas e grupos. O cliente SMB listou compartilhamentos dos tipos disco e IPC e registrou uma reconexão com SMB1 para consultar o grupo de trabalho. 

### Etapa 07 — Password spraying

**Objetivo.** Entender o risco de senhas previsíveis usadas em várias contas e interpretar o registro de autenticação SMB.

**Ferramentas.** Medusa 2.3 e serviço SMB/Samba.

No *password spraying*, uma mesma senha comum ou um pequeno conjunto de senhas comuns é associado a tentativas em diversas contas. Na força bruta tradicional, muitas senhas são testadas contra uma mesma conta. A reutilização de uma credencial entre serviços amplia o impacto potencial quando ela é aceita em mais de um ponto de acesso. 

<img src="images/08-password-spraying.png" alt="">

**Resultado observado.** O Medusa indicou que a mesma credencial observada no FTP também foi aceita no SMB e sinalizou acesso permitido a um recurso administrativo. 

<img src="images/09-login-smb.png" alt="">

### Etapa 08 — Análise dos resultados

O objetivo desta etapa foi avaliar o que cada registro comprova sobre conectividade, serviços expostos e autenticação. Comparei as saídas de ICMP, Nmap, Medusa, Enum4linux, dos clientes FTP e SMB e do navegador, buscando respostas independentes que sustentassem os resultados das ferramentas de auditoria.

| Área | Resultado observado |
| --- | --- |
| Conectividade e reconhecimento | O Kali recebeu respostas ICMP. O Nmap identificou cinco portas TCP abertas no recorte consultado. |
| FTP | O Medusa registrou a aceitação de uma credencial de laboratório em duas execuções. Na verificação pelo cliente FTP, o servidor confirmou o login com o código `230`. |
| DVWA | O navegador registrou uma falha de login. A saída do Medusa exibiu avisos e um indicador de sucesso sem confirmação de uma sessão autenticada no DVWA. |
| SMB | As consultas retornaram informações de contas, grupos e compartilhamentos. O Medusa sinalizou a aceitação da mesma credencial observada no FTP. A saída agrupada por conta limita o que se pode concluir sobre a ordem das tentativas. |

## Prevenção e mitigação

| Controle | Aplicação aos riscos estudados |
| --- | --- |
| Senhas fortes e exclusivas | Usar senhas longas e exclusivas, substituir credenciais padrão e rejeitar senhas conhecidas por serem comuns ou comprometidas. Senhas exclusivas reduzem o impacto da exposição de uma credencial sobre outros serviços. |
| Autenticação multifator (MFA) | Habilitar MFA nos pontos de autenticação compatíveis, especialmente em aplicações web e contas administrativas. Quando um serviço legado não oferece MFA, priorizar a migração para uma solução que permita o controle. |
| Limitação de tentativas | Para formulários web e outros serviços que ofereçam o recurso, limitar tentativas por conta e combinar esse sinal com padrões por origem e entre várias contas. Usar atrasos progressivos ou bloqueios temporários de acordo com o impacto sobre usuários legítimos. |
| Monitoramento de logs | Centralizar os eventos de autenticação e acompanhar falhas por conta, por origem e por serviço. Criar alertas para séries de falhas em várias contas e para sucessos relevantes após tentativas repetidas. |
| Segmentação de redes | Restringir quais origens podem alcançar FTP, aplicações web administrativas e SMB. Limitar o tráfego entre segmentos aos fluxos necessários e manter ambientes de treinamento isolados da rede de produção. |
| Princípio do menor privilégio | Revisar permissões nas contas e nos compartilhamentos SMB, limitar a enumeração anônima onde aplicável e separar funções comuns de funções administrativas. |
| Atualização de sistemas | Manter servidores, clientes e dependências em versões com suporte. Planejar a migração de componentes legados como SMBv1 e aplicar correções de segurança. |
| Desativação de serviços desnecessários | Remover serviços e portas sem uso do inventário e confirmar que somente os recursos necessários estão acessíveis. Avaliar se compartilhamentos legados e acesso anônimo ainda são necessários. |
| Protocolos seguros | Usar SFTP para transferência de arquivos e HTTPS para proteger o login web em trânsito. Em SMB, priorizar SMB 3 e exigir assinatura e criptografia conforme a política de segurança e a compatibilidade dos clientes. |

Essas medidas são recomendações para ambientes reais. A validação dos controles ficou fora do escopo da atividade registrada.


## Conhecimentos adquiridos

- Virtualização e redes de computadores com duas VMs em um segmento Host-only.
- Fundamentos de cibersegurança, reconhecimento de serviços e análise da exposição de rede.
- Avaliação de mecanismos de autenticação e interpretação de sinais de acesso nos serviços estudados.
- Análise de vulnerabilidades, seleção de medidas preventivas e documentação técnica de evidências.

## Conclusão

O laboratório reuniu, em um mesmo exercício, a preparação da infraestrutura, a verificação de serviços e a análise de evidências de autenticação. A confirmação do FTP pelo próprio servidor e a ausência de confirmação no DVWA mostraram a importância de confrontar o resultado de uma ferramenta com a resposta do serviço. No SMB, a exposição de informações e a aceitação de uma credencial também observada no FTP deram contexto prático ao papel do menor privilégio e de senhas exclusivas.

## Referências

- [DIO — Bootcamp Santander – Cibersegurança do Zero à Prática](https://web.dio.me/track/bootcamp-santander-ciberseguranca-do-zero-a-pratica)
- [Oracle — Manual de redes virtuais do VirtualBox](https://docs.oracle.com/en/virtualization/virtualbox/7.1/user/networkingdetails.html)
- [Nmap — Guia de referência](https://nmap.org/book/man.html)
- [OWASP — Guia de autenticação](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

## Autor

**Matheus Rattes**

- [GitHub](https://github.com/rattes-matheus)
- [LinkedIn](https://linkedin.com/in/matheus-rattes-9a4023379/)
- [Portfólio](https://matheus-rattes.vercel.app/)
