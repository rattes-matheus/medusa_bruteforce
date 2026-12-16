# Prevenção e mitigação

[Voltar ao README](../README.md) · [Consultar os resultados](../README.md#etapa-08--análise-dos-resultados)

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

## Referências técnicas

- [NIST — Diretrizes de autenticação e gerenciamento de autenticadores](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [OWASP — Guia de autenticação](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [Microsoft Learn — Gerenciamento de versões do protocolo SMB](https://learn.microsoft.com/en-us/windows-server/storage/file-server/troubleshoot/detect-enable-and-disable-smbv1-v2-v3)
- [Microsoft Learn — Assinatura SMB](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-signing)
- [Microsoft Learn — Criptografia SMB](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-security)
