# Laboratório de monitoramento com Zabbix e Grafana

Laboratório de NOC que roda em Docker: o Zabbix monitora um servidor, detecta a queda de um serviço e abre um alerta, e o Grafana mostra o estado do ambiente em um dashboard.

## O que o laboratório faz

- Coleta CPU, memória e disco do servidor com o Zabbix Agent 2.
- Verifica a cada 30 segundos se a porta 3000 do Grafana responde.
- Dispara o alerta "Grafana fora do ar" (severidade High) quando a porta deixa de responder.
- Mostra CPU, memória e o status do Grafana (Online ou Offline) em um dashboard do Grafana alimentado pelo Zabbix.

## Componentes

| Serviço | Imagem | Porta |
| --- | --- | --- |
| PostgreSQL (banco do Zabbix) | postgres:16-alpine | interna |
| Zabbix Server | zabbix-server-pgsql 7.0 | 10051 |
| Zabbix Web | zabbix-web-nginx-pgsql 7.0 | 8080 |
| Zabbix Agent 2 | zabbix-agent2 7.0 | interna |
| Grafana com plugin Zabbix | grafana/grafana | 3000 |

## Como subir

1. Instale o Docker Desktop (no Windows, ative a virtualização na BIOS: SVM Mode em processadores AMD, Intel VT-x em Intel).
2. Copie `.env.example` para `.env` e defina a senha do banco.
3. Rode `docker compose up -d`.
4. Acesse o Zabbix em `http://localhost:8080` (usuário `Admin`, senha inicial `zabbix`, troque no primeiro acesso).
5. No host "Zabbix server", troque a interface do agente para DNS name `zabbix-agent`.
6. Acesse o Grafana em `http://localhost:3000`, ative o plugin Zabbix e crie a fonte de dados com a URL `http://zabbix-web:8080/api_jsonrpc.php`.

## Item e trigger criados

- Item: `net.tcp.service[tcp,grafana,3000]`, intervalo de 30 s.
- Trigger: `last(/Zabbix server/net.tcp.service[tcp,grafana,3000])=0`, severidade High, nome "Grafana fora do ar".

## Teste de incidente

Parei o contêiner com `docker stop grafana` e acompanhei o ciclo completo em Monitoring, Problems.

| Etapa | Evidência |
| --- | --- |
| Alerta disparado (PROBLEM) às 06:02:04 PM | `docs/problema.png` |
| Recuperado (RESOLVED) às 06:03:01 PM, 57 s depois | `docs/resolvido.png` |

Depois rodei `docker start grafana` e o Zabbix fechou o problema sozinho.

## Dashboard

Três painéis no Grafana: CPU do servidor, memória em uso e status do Grafana. O JSON do dashboard está em `dashboard/noc-lab.json`.

![Dashboard](docs/dashboard.png)

## Próximos passos

- Notificação do alerta por Telegram ou e-mail.
- Monitorar outros serviços e hosts com agentes adicionais.
- Documentar um runbook de resposta para cada trigger.
