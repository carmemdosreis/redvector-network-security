# RedVector — Segurança de Redes

Projeto de grupo da unidade curricular de Segurança Informática em Redes e Sistemas (SIRS), realizado no Instituto Superior Técnico no ano letivo 2025/26. O projeto consistiu em proteger a infraestrutura de rede de uma empresa fictícia num laboratório emulado com Kathará.

**Classificação do projeto:** 19/20.


## Desafio e arquitetura

Como permitir que dois engenheiros trabalhem à distância sem lhes dar acesso direto aos servidores de desenvolvimento e de teste? Esse foi um dos desafios da RedVector, uma empresa fictícia com um escritório em Oeiras, serviços alojados na cloud e redes internas com diferentes requisitos de acesso.

Emulámos a infraestrutura em Kathará e partimos do diagrama da rede para definir quem podia iniciar cada ligação, a que serviço e a partir de que segmento.

| Cenário | Decisão de segurança |
| --- | --- |
| Engenheiros em teletrabalho | A VPN protege a ligação ao escritório e dá acesso à rede corporativa. As redes isoladas ficam fora do alcance direto dos clientes remotos. |
| Administração de servidores internos | Uma máquina da rede corporativa pode iniciar sessões SSH nos servidores isolados com autenticação por chave pública. Esses servidores ficam isolados entre si. |
| Site público na cloud | O servidor web está acessível por HTTP a partir da Internet e da rede corporativa. O acesso ao site e a administração dos servidores seguem regras distintas. |

A política de filtragem segue o princípio de **bloqueio por omissão**: cada ligação tem de ser explicitamente permitida. Distribuímos a filtragem por duas firewalls, uma na fronteira entre a Internet e o escritório e outra entre os segmentos internos. O laboratório inclui ainda um sensor Snort para monitorizar o tráfego e emitir alertas.
