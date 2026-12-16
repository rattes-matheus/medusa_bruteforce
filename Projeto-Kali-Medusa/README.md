# Projeto Kali Medusa

![Kali Linux](images/badges/kali-linux.svg)
![Medusa 2.3](images/badges/medusa.svg)
![Oracle VirtualBox](images/badges/virtualbox.svg)
![Zorin OS](images/badges/zorin-os.svg)

Meu primeiro projeto prático de cibersegurança, desenvolvido no Bootcamp **Santander – Cibersegurança do Zero à Prática**, da DIO, como parte do desafio **Criando um Ataque de Brute Force de Senhas com Medusa e Kali Linux**.

O projeto documenta a identificação de serviços e a avaliação de mecanismos de autenticação em uma máquina propositalmente vulnerável. Todas as atividades práticas foram realizadas em um laboratório virtual autorizado e controlado.

## Objetivos

- Montar um ambiente virtual e verificar a comunicação entre as máquinas.
- Identificar serviços expostos e estudar a autenticação em FTP, HTTP e SMB.
- Interpretar os resultados com base nas capturas e relacionar os riscos a controles defensivos.

## Tecnologias e ferramentas

| Tecnologia | Finalidade | Registro no projeto |
| --- | --- | --- |
| Zorin OS | Sistema operacional hospedeiro. | Ambiente informado pelo autor. |
| Oracle VirtualBox | Hospedagem das duas máquinas virtuais e configuração da rede Host-only. | Ambiente informado pelo autor. O [reconhecimento](docs/02-reconhecimento.md#etapa-03--reconhecimento-de-serviços) identificou uma interface de rede virtual da Oracle. |
| Kali Linux | Estação de trabalho para as atividades de auditoria. | [Terminal e conectividade](docs/01-ambiente.md#etapa-02--verificação-da-conectividade). |
| Metasploitable 2 | Máquina virtual propositalmente vulnerável que hospeda os serviços estudados. | [Identificação do ambiente e dos serviços](docs/05-smb.md#etapa-06--enumeração-smb). |
| Medusa 2.3 | Ferramenta de auditoria de autenticação usada nos estudos de FTP, HTTP e SMB. | [FTP](docs/03-ftp.md), [DVWA](docs/04-dvwa.md) e [SMB](docs/05-smb.md). |
| Nmap | Identificação de portas abertas e serviços de rede. | [Reconhecimento](docs/02-reconhecimento.md). |
| DVWA | Aplicação web intencionalmente vulnerável para estudar segurança de aplicações. | [Formulário de login](docs/04-dvwa.md). |
| Enum4linux | Consulta de informações expostas por serviços SMB/Samba. | [Enumeração de contas e grupos](docs/05-smb.md#etapa-06--enumeração-smb). |
| SMBClient (`smbclient`) | Cliente SMB usado para listar compartilhamentos. | [Listagem de compartilhamentos](docs/05-smb.md#etapa-06--enumeração-smb). |
| FTP e cliente FTP | Protocolo de transferência de arquivos e cliente usado para conferir a resposta do servidor ao login. | [Confirmação do login](docs/03-ftp.md). |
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

## Etapas do laboratório

| Etapa | Atividade | Relatório |
| --- | --- | --- |
| 01 | Preparação do ambiente | [Máquinas virtuais e rede](docs/01-ambiente.md#etapa-01--preparação-do-ambiente) |
| 02 | Verificação da conectividade | [Respostas ICMP](docs/01-ambiente.md#etapa-02--verificação-da-conectividade) |
| 03 | Reconhecimento de serviços | [Inventário das portas consultadas](docs/02-reconhecimento.md) |
| 04 | Auditoria de autenticação FTP | [Registros do Medusa e confirmação pelo cliente](docs/03-ftp.md) |
| 05 | Autenticação em formulários web | [Página de login do DVWA e saída do Medusa](docs/04-dvwa.md) |
| 06 | Enumeração SMB | [Contas, grupos e compartilhamentos](docs/05-smb.md#etapa-06--enumeração-smb) |
| 07 | Password spraying | [Conceito e interpretação do registro SMB](docs/05-smb.md#etapa-07--password-spraying) |
| 08 | Análise dos resultados | [Evidências e resultados observados](#etapa-08--análise-dos-resultados) |

## Etapa 08 — Análise dos resultados

O objetivo desta etapa foi avaliar o que cada registro comprova sobre conectividade, serviços expostos e autenticação. Comparei as saídas de ICMP, Nmap, Medusa, Enum4linux, dos clientes FTP e SMB e do navegador, buscando respostas independentes que sustentassem os resultados das ferramentas de auditoria.

| Área | Resultado observado |
| --- | --- |
| Conectividade e reconhecimento | O Kali recebeu respostas ICMP. O Nmap identificou cinco portas TCP abertas no recorte consultado. |
| FTP | O Medusa registrou a aceitação de uma credencial de laboratório em duas execuções. O próprio servidor confirmou o login durante a verificação pelo cliente FTP. |
| DVWA | O navegador registrou uma falha de login. A saída do Medusa exibiu avisos e um indicador de sucesso sem confirmação de uma sessão autenticada no DVWA. |
| SMB | As consultas retornaram informações de contas, grupos e compartilhamentos. O Medusa sinalizou a aceitação da mesma credencial observada no FTP. A saída agrupada por conta limita o que se pode concluir sobre a ordem das tentativas. |

<img src="images/05-ftp-login-confirmado.png" alt="Resposta 230 do servidor FTP confirmando o login" width="362">

*O código 230 na resposta do servidor FTP confirma a autenticação no laboratório. As capturas publicáveis mantêm as dimensões originais e receberam máscaras opacas sobre dados sensíveis.*

## Prevenção e mitigação

Os principais controles estudados foram senhas fortes e exclusivas, MFA onde houver suporte, limitação de tentativas, monitoramento de logs, segmentação, menor privilégio, atualização de sistemas, desativação de serviços desnecessários e adoção de protocolos seguros. O [guia de mitigação](docs/06-mitigacoes.md) relaciona cada controle aos serviços e aos riscos observados.

## Conhecimentos adquiridos

- Virtualização e redes de computadores com duas VMs em um segmento Host-only.
- Fundamentos de cibersegurança, reconhecimento de serviços e análise da exposição de rede.
- Avaliação de mecanismos de autenticação e interpretação de sinais de acesso nos serviços estudados.
- Análise de vulnerabilidades, seleção de medidas preventivas e documentação técnica de evidências.

## Conclusão

O laboratório reuniu, em um mesmo exercício, a preparação da infraestrutura, a verificação de serviços e a análise de evidências de autenticação. A confirmação do FTP pelo próprio servidor e a ausência de confirmação no DVWA mostraram a importância de confrontar o resultado de uma ferramenta com a resposta do serviço. No SMB, a exposição de informações e a aceitação de uma credencial também observada no FTP deram contexto prático ao papel do menor privilégio e de senhas exclusivas.

## Referências

- [DIO — Bootcamp Santander – Cibersegurança do Zero à Prática](https://web.dio.me/track/bootcamp-santander-ciberseguranca-do-zero-a-pratica)
- [DIO — Apresentação pública do bootcamp](https://www.youtube.com/watch?v=B5NXtnAT2FQ)
- [Oracle — Manual de redes virtuais do VirtualBox](https://docs.oracle.com/en/virtualization/virtualbox/7.1/user/networkingdetails.html)
- [Nmap — Guia de referência](https://nmap.org/book/man.html)
- [OWASP — Guia de autenticação](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

## Autor

**Matheus Rattes**

- [GitHub](https://github.com/rattes-matheus)
- [LinkedIn](https://linkedin.com/in/matheus-rattes-9a4023379/)
- [Portfólio](https://matheus-rattes.vercel.app/)
