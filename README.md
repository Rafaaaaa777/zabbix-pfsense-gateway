# Monitoramento de Gateways pfSense com Zabbix

Projeto de integração entre **Zabbix** e **pfSense** para coletar informações de gateways por meio de um script PHP executado no pfSense e de um template de monitoramento do Zabbix.

Este repositório é um fork do projeto original de [lndgoncalves/zabbix-pfsense-gateway](https://github.com/lndgoncalves/zabbix-pfsense-gateway).

## Componentes

| Arquivo | Finalidade |
| --- | --- |
| `gateway.php` | Script executado no pfSense para consultar informações do gateway |
| `userparameterpfsense.conf` | Parâmetro personalizado para integração com o agente Zabbix |
| `Zabbix-Template-PFSense-Gateways.xml` | Template para importação no Zabbix |
| `auto-config.sh` | Script de apoio à configuração automatizada |

## Visão geral da integração

1. O Zabbix Agent recebe um UserParameter relacionado ao gateway.
2. O parâmetro executa o script PHP no pfSense.
3. O script consulta as informações disponíveis no firewall.
4. O Zabbix coleta os valores e os associa aos itens do template importado.

## Pré-requisitos identificados no procedimento original

- pfSense com acesso administrativo para configuração.
- Zabbix Server e agente configurados.
- PHP disponível no pfSense.
- Arquivos do projeto instalados nos caminhos esperados.

## Configuração

O procedimento original prevê instalar o pacote `sudo`, disponibilizar o script em `/scripts/gateway.php`, configurar o UserParameter do agente e importar o arquivo XML no Zabbix.

Antes de executar o procedimento automatizado, revise o conteúdo de `auto-config.sh` e de `gateway.php`. Não execute scripts remotos sem antes verificar o código e a origem.

## Atenção às permissões

A configuração original menciona conceder permissões sudo sem senha ao grupo `wheel) e adicionar o usuário do Zabbix a esse grupo. Essa concessão pode dar privilégios excessivos ao agente.

Em ambientes reais, prefira uma regra sudo restrita ao comando estritamente necessário, revise proprietário e permissões dos arquivos e limite o acesso administrativo ao mínimo indispensável.

## Objetivo

Praticar monitoramento de infraestrutura, integração entre Zabbix e pfSense, parâmetros personalizados do agente e coleta de métricas de gateways.

## Créditos

Projeto original: [lndgoncalves/zabbix-pfsense-gateway](https://github.com/lndgoncalves/zabbix-pfsense-gateway).
