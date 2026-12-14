# Domínio gratuito com DuckDNS

Este tutorial apresenta como criar um subdomínio gratuito no DuckDNS apontando para uma VM, e como mantê-lo atualizado quando o IP da VM muda.

!!! info "Quem precisa deste tutorial?"
    Este tutorial é para quem usa uma VM **sem domínio próprio**, como no Google Cloud. Quem usa o **Azure** não precisa dele: o Azure fornece um nome DNS para a VM (`<nome>.<regiao>.cloudapp.azure.com`), configurado no [Tutorial 06](tutorial06.md#pre-requisito-um-dominio).

Os exemplos usam os seguintes nomes, que você deve substituir pelos seus:

| Nome | Significado |
|---|---|
| `<subdominio>` | nome escolhido no DuckDNS (ex. `meusite`, para `meusite.duckdns.org`) |
| `<token>` | *token* da sua conta no DuckDNS |
| `<ip-externo>` | IP externo da VM, exibido no painel do provedor de nuvem |

## Criando o subdomínio

1. Acesse [duckdns.org](https://www.duckdns.org) e entre com sua conta Google ou GitHub;
2. No campo *sub domain*, digite o nome desejado e clique em *add domain*;
3. No campo *current ip*, informe o IP externo da VM e clique em *update ip*;
4. Anote o *token* exibido no topo da página.

!!! danger "Importante!"
    O *token* permite alterar os seus domínios. Não o compartilhe nem o envie para o repositório.

## Atualizando o IP automaticamente

Em provedores como o Google Cloud, o IP externo da VM muda quando ela é desligada e ligada novamente. Para que o domínio acompanhe o IP, configure a VM para atualizar o DuckDNS periodicamente. Acesse a VM via SSH e abra o *crontab* do seu usuário:

```bash
crontab -e
```

Adicione as linhas abaixo ao final do arquivo, substituindo o subdomínio e o *token*:

```
@reboot sleep 30 && curl -s "https://www.duckdns.org/update?domains=<subdominio>&token=<token>&ip=" > /dev/null
*/5 * * * * curl -s "https://www.duckdns.org/update?domains=<subdominio>&token=<token>&ip=" > /dev/null
```

A primeira linha atualiza o IP 30 segundos após a VM ligar, e a segunda a cada 5 minutos. Com o `ip=` vazio, o DuckDNS usa o IP de quem fez a requisição, ou seja, o IP externo da VM.

Teste a atualização executando o comando manualmente. A resposta deve ser `OK`:

```bash
curl "https://www.duckdns.org/update?domains=<subdominio>&token=<token>&ip="
```

## Verificando o DNS

Verifique se o domínio aponta para o IP da VM:

```bash
getent hosts <subdominio>.duckdns.org
```

O comando deve exibir o IP externo da VM. Se não exibir, aguarde alguns minutos e tente novamente.

## Usando o domínio

Adicione o domínio ao `ALLOWED_HOSTS` no `.env` do servidor para acessar o sistema por `http://<subdominio>.duckdns.org` (o [Tutorial 06](tutorial06.md) mostra como). A partir daqui, use o domínio em vez do IP: ele continua válido mesmo quando o IP muda.

## Solução de Problemas

| Erro | Causa provável |
|---|---|
| `curl` de atualização retorna `KO` | O subdomínio ou o *token* estão errados |
| `getent hosts` não retorna nada | O subdomínio foi digitado errado ou o DNS ainda não propagou. Aguarde alguns minutos |
| Site não abre depois de religar a VM | O IP mudou e o DuckDNS ainda não foi atualizado. Aguarde 5 minutos ou execute o `curl` de atualização manualmente |
