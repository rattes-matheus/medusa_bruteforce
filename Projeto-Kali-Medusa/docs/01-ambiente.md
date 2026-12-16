# Ambiente e conectividade

[Voltar ao README](../README.md) · [Seguir para reconhecimento](02-reconhecimento.md)

## Etapa 01 — Preparação do ambiente

**Objetivo.** Montar um laboratório virtual controlado para estudar serviços e autenticação.

**Ferramentas.**  Oracle VirtualBox, Kali Linux e Metasploitable 2.

No VirtualBox, foram preparadas duas máquinas virtuais com papéis distintos. O Kali foi usado como estação de auditoria e o Metasploitable 2 como servidor intencionalmente vulnerável. As interfaces virtuais das VMs foram configuradas na mesma rede Host-only, conforme a [topologia do projeto](../README.md#ambiente-e-topologia).

**Resultado e evidência.** A instalação e a configuração dos adaptadores foram informadas pelo autor. O registro visual começa na etapa seguinte, com o ambiente em funcionamento e as VMs se comunicando.

## Etapa 02 — Verificação da conectividade

**Objetivo.** Verificar se o Kali conseguia alcançar o Metasploitable 2 antes de avaliar seus serviços.

**Ferramentas.** Kali Linux, Metasploitable 2 e utilitário de diagnóstico ICMP.

O teste de conectividade verifica se o destino responde no nível de rede. Uma resposta ICMP estabelece que havia comunicação entre os sistemas naquele momento. A disponibilidade das aplicações foi avaliada no reconhecimento de serviços.

<img src="../images/01-ping.png" alt="Respostas ICMP consecutivas recebidas no Kali" width="740">

**Resultado observado.** O terminal do Kali recebeu respostas consecutivas do destino. Esse resultado sustentou a continuidade do laboratório dentro da rede virtual.
