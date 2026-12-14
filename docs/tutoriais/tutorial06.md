# Configuração de HTTPS com nginx e Let's Encrypt

Este tutorial apresenta como configurar um certificado HTTPS do Let's Encrypt para um sistema Django servido pelo nginx em uma VM Debian (ex. Google Cloud ou Azure).

!!! warning "Atenção!"
    Antes de seguir este tutorial, certifique-se de que você estudou o conteúdo da aula sobre HTTPS e certificados digitais. Este tutorial assume que o seu sistema já está funcionando com nginx e Gunicorn, instalado diretamente na VM ([Tutorial 03](tutorial03.md)) **ou** com Docker Compose ([Tutorial 04](tutorial04.md)), e que a VM permite tráfego HTTP e HTTPS (portas 80 e 443).

## Qual é o seu caso?

O HTTPS é configurado sempre no **nginx instalado na VM**, com o *certbot*. O que muda é o que existe antes de começar:

=== "nginx na VM (Tutorial 03)"

    O nginx da VM já existe e atende o sistema. Basta configurar o domínio e o certificado nele:

    ```mermaid
    flowchart TD
        A[Navegador] -- HTTPS --> B["nginx da VM<br>certificado e estáticos"]
        B -- socket --> C[Gunicorn]
    ```

=== "Docker Compose (Tutorial 04)"

    Não há nginx na VM: quem responde na porta 80 é o container `nginx`. Neste tutorial, você instala o nginx na VM para ficar **na frente** dos containers, como proxy reverso:

    ```mermaid
    flowchart TD
        A[Navegador] -- HTTPS --> B["nginx da VM<br>certificado"]
        subgraph Docker Compose
            C["container nginx<br>estáticos"] --> D["container web<br>Gunicorn"]
        end
        B -- "HTTP, porta 8080" --> C
    ```

    - **nginx da VM**: recebe as requisições nas portas 80 e 443, cuida do certificado e repassa tudo para o container. Não conhece o Django nem os arquivos estáticos;
    - **container nginx**: continua como no Tutorial 04, entregando os estáticos e *media* e repassando o restante ao Gunicorn. Passa a escutar apenas em `127.0.0.1:8080`, acessível somente pela própria VM.

    !!! info "Por que não configurar o HTTPS dentro do container?"
        O *certbot* instalado na VM obtém **e** configura o certificado no nginx da VM (`certbot --nginx`), e o renova automaticamente. Com o nginx apenas no container, seria preciso montar os certificados no container, escrever a configuração de HTTPS à mão e recarregar o container a cada renovação. Com o nginx da VM na frente, o processo de HTTPS fica igual ao do Tutorial 03, e os arquivos do projeto mudam pouco.

Depois da Parte 1, os passos são os mesmos nos dois casos. Nas partes em que são diferentes, o tutorial mostra duas abas: siga apenas a do seu caso.

## Visão Geral

1. Preparar o nginx da VM e o Django para responder pelo domínio;
2. Obter o certificado com o *certbot*, que também configura o nginx da VM;
3. Ativar as configurações de segurança do Django para HTTPS.

Os exemplos usam os seguintes nomes, que você deve substituir pelos seus:

| Nome | Significado |
|---|---|
| `<projeto>` | nome da pasta do seu projeto Django (o mesmo do Tutorial 03 ou 04) |
| `<dominio>` | domínio que aponta para a VM (ex. `meusite.duckdns.org` ou `meusite.brazilsouth.cloudapp.azure.com`) |
| `<ip-externo>` | IP externo (público) da VM, exibido no console do provedor |

## Pré-requisito: um domínio

O Let's Encrypt não emite certificados para endereços IP: é preciso um domínio apontando para a VM. A forma de obtê-lo depende do provedor:

=== "Google Cloud"

    O Google Cloud não fornece um nome para a VM. Crie um subdomínio gratuito no DuckDNS seguindo o [Tutorial 05](tutorial05.md). O seu `<dominio>` será `<subdominio>.duckdns.org`.

=== "Azure"

    O Azure fornece um nome DNS para o IP público da VM, sem precisar de outro serviço:

    1. No portal do Azure, abra a VM e, na página **Visão geral**, clique no link ao lado de **Nome DNS** (aparece como *Não configurado*);
    2. Na página do IP público, preencha o **Rótulo do nome DNS** (ex. `meusite`) e clique em **Salvar**;
    3. O seu `<dominio>` será o nome completo exibido abaixo do campo, no formato `meusite.<regiao>.cloudapp.azure.com`.

    O nome acompanha o IP público da VM, então não é preciso atualizá-lo manualmente.

    Verifique também se as portas 80 e 443 estão liberadas em **Rede** > **Configurações de rede** (regras de entrada para HTTP e HTTPS).

Antes de continuar, verifique se o domínio aponta para o IP da VM:

```bash
getent hosts <dominio>
```

## Parte 1: Preparando o servidor

### Django

No arquivo `.env` do projeto, no servidor, adicione o domínio ao `ALLOWED_HOSTS`:

```env
ALLOWED_HOSTS=<dominio>,<ip-externo>
```

Recarregue o `.env`:

=== "nginx na VM (Tutorial 03)"

    ```bash
    sudo systemctl restart <projeto>_gunicorn.service
    ```

=== "Docker Compose (Tutorial 04)"

    ```bash
    cd ~/<projeto>
    docker compose up -d
    ```

    O `docker compose restart` não relê o `.env`: use o `up -d`, que recria o container `web` com as novas variáveis.

### nginx

=== "nginx na VM (Tutorial 03)"

    No arquivo `/etc/nginx/sites-available/<projeto>`, troque o `server_name`:

    ```nginx
    server_name <dominio>;
    ```

    O *certbot* usa o `server_name` para encontrar o site que deve receber o certificado.

    Verifique a configuração e recarregue o nginx:

    ```bash
    sudo nginx -t
    sudo systemctl reload nginx
    ```

=== "Docker Compose (Tutorial 04)"

    #### Liberando a porta 80 para o nginx da VM

    A porta 80 da VM está ocupada pelo container `nginx`. Na máquina local, altere a porta do serviço `nginx` no `docker-compose.yml`:

    ```yaml
      nginx:
        # ...
        ports:
          - "127.0.0.1:8080:80"
    ```

    - `8080:80`: a porta 80 do container passa a ser acessada pela porta 8080 da VM;
    - `127.0.0.1`: a porta só é aberta para a própria VM. Sem isso, o container ficaria acessível pela internet em `http://<ip-externo>:8080`, sem HTTPS.

    Na sua máquina, o sistema passa a ser acessado em `http://localhost:8080`.

    #### Repassando o protocolo original

    O Django descobre se a requisição chegou por HTTPS pelo cabeçalho `X-Forwarded-Proto`. O nginx da VM envia `https`, mas o container `nginx` sobrescreve o cabeçalho com `$scheme`, que para ele é sempre `http`. Isso causa um *loop* de redirecionamento na Parte 3.

    No `nginx/nginx.conf`, adicione dentro do bloco `http`, antes do `upstream`:

    ```nginx
        # Usa o protocolo informado pelo nginx da VM, se houver;
        # senão, o protocolo da própria requisição
        map $http_x_forwarded_proto $forwarded_proto {
            default $http_x_forwarded_proto;
            ""      $scheme;
        }
    ```

    E troque a linha do `X-Forwarded-Proto` na `location /`:

    ```nginx
                proxy_set_header X-Forwarded-Proto $forwarded_proto;
    ```

    Assim o container funciona tanto atrás do nginx da VM quanto sozinho, na sua máquina.

    Faça o *commit*, envie para o repositório e, no servidor, atualize o projeto:

    ```bash
    cd ~/<projeto>
    git pull
    docker compose up -d
    ```

    Verifique se o container responde na porta 8080:

    ```bash
    curl -I http://127.0.0.1:8080
    ```

    A resposta deve ser `200 OK` (ou `302 Found`, se a página inicial redirecionar para o login). Neste momento, o sistema não está acessível pelo navegador: nada responde na porta 80.

    #### Instalando o nginx na VM

    ```bash
    sudo apt install nginx
    ```

    Crie o arquivo `/etc/nginx/sites-available/<projeto>`:

    ```bash
    sudo nano /etc/nginx/sites-available/<projeto>
    ```

    ```nginx
    server {
        listen 80;
        server_name <dominio>;
        client_max_body_size 10M;

        location / {
            proxy_pass http://127.0.0.1:8080;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
    ```

    - Não há `location /static/` nem `/media/`: tudo é repassado ao container, que continua entregando esses arquivos;
    - O `client_max_body_size` precisa estar nos dois nginx, pois cada um tem o seu limite de upload;
    - O *certbot* usa o `server_name` para encontrar o site que deve receber o certificado.

    Ative o site, desative o site padrão do nginx, verifique a configuração e recarregue:

    ```bash
    sudo ln -s /etc/nginx/sites-available/<projeto> /etc/nginx/sites-enabled/
    sudo rm /etc/nginx/sites-enabled/default
    sudo nginx -t
    sudo systemctl reload nginx
    ```

Acesse `http://<dominio>` no navegador e verifique se o sistema abre, inclusive o `/admin` com seus estilos.

## Parte 2: Certificado HTTPS

A partir daqui, os passos são os mesmos nos dois casos: o certificado é configurado no nginx da VM.

### Instalando o certbot

```bash
sudo apt install certbot python3-certbot-nginx
```

### Obtendo o certificado

```bash
sudo certbot --nginx -d <dominio>
```

Na primeira execução, o *certbot* pergunta:

- Um email para avisos importantes sobre a conta;
- Se você aceita os termos de uso (responda `Y`);
- Se deseja compartilhar o email com a EFF (opcional).

Em seguida, ele realiza o desafio HTTP-01, emite o certificado e altera a configuração do nginx. Ao final, deve aparecer a mensagem `Successfully deployed certificate`.

### O que o certbot alterou

Abra o arquivo `/etc/nginx/sites-available/<projeto>`. O *certbot* adicionou as linhas marcadas com `# managed by Certbot`:

```nginx
server {
    server_name <dominio>;
    client_max_body_size 10M;

    # ... locations do seu sistema ...

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/<dominio>/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/<dominio>/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

server {
    if ($host = <dominio>) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

    listen 80;
    server_name <dominio>;
    return 404; # managed by Certbot
}
```

- O primeiro bloco passou a escutar na porta 443, com o certificado (`fullchain.pem`) e a chave privada (`privkey.pem`);
- O segundo bloco responde na porta 80 e redireciona (301) para o HTTPS.

No caso do Docker, nada muda nos containers: o nginx da VM recebe o HTTPS e continua repassando as requisições por HTTP para `127.0.0.1:8080`.

Acesse `https://<dominio>` no navegador. O cadeado deve aparecer na barra de endereços. Teste também o redirecionamento:

```bash
curl -I http://<dominio>
```

A resposta deve ser `301 Moved Permanently`, com `Location: https://...`.

!!! warning "Acesso pelo IP"
    O certificado é válido apenas para o domínio. Acessar `https://<ip-externo>` exibe um alerta de segurança no navegador. Use sempre o domínio.

### Renovação automática

O pacote do *certbot* instala um *timer* do systemd que tenta renovar os certificados duas vezes por dia e recarrega o nginx após a renovação. Verifique se ele está ativo:

```bash
systemctl list-timers certbot.timer
```

Teste a renovação sem emitir um novo certificado:

```bash
sudo certbot renew --dry-run
```

!!! info "Limites do Let's Encrypt"
    O Let's Encrypt limita o número de tentativas e de certificados emitidos por domínio. Se algo der errado, corrija o problema antes de tentar novamente. Para testes, use `--dry-run` ou `--test-cert`, que usam o ambiente de testes do Let's Encrypt.

## Parte 3: Django com HTTPS

### Modificando o settings.py

Na máquina local, adicione ao final do `config/settings.py`:

```python
if os.getenv("USE_HTTPS") == "True":
    # Indica ao Django que a requisição chegou ao nginx via HTTPS
    SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")
    # Redireciona requisições HTTP para HTTPS
    SECURE_SSL_REDIRECT = True
    # Cookies de sessão e CSRF enviados apenas por HTTPS
    SESSION_COOKIE_SECURE = True
    CSRF_COOKIE_SECURE = True
    # HSTS: o navegador passa a usar apenas HTTPS por 1 hora
    SECURE_HSTS_SECONDS = 3600
```

O código é o mesmo nos dois casos: em ambos, o nginx da VM recebe o HTTPS e repassa a requisição por HTTP, informando o protocolo original no cabeçalho `X-Forwarded-Proto`. No Docker, o container `nginx` repassa esse cabeçalho ao Gunicorn graças ao `map` da Parte 1.

Adicione a nova variável ao `.env.exemplo`:

```env
USE_HTTPS=False
```

Faça o *commit* e envie as alterações para o repositório.

### Atualizando o servidor

No servidor, adicione ao `.env`:

```env
USE_HTTPS=True
```

Atualize o projeto:

=== "nginx na VM (Tutorial 03)"

    ```bash
    cd ~/<projeto>
    git pull
    sudo systemctl restart <projeto>_gunicorn.service
    ```

=== "Docker Compose (Tutorial 04)"

    ```bash
    cd ~/<projeto>
    git pull
    docker compose up -d --build
    ```

    O `--build` é necessário porque o `settings.py` mudou e o código fica dentro da imagem.

Acesse o sistema pelo domínio e faça login no `/admin` para verificar se tudo funciona.

### Verificando a configuração

=== "nginx na VM (Tutorial 03)"

    ```bash
    source venv/bin/activate
    python manage.py check --deploy
    ```

=== "Docker Compose (Tutorial 04)"

    ```bash
    docker compose exec web python manage.py check --deploy
    ```

Os avisos de HTTPS do Tutorial 03/04 devem ter desaparecido. Os avisos que restam são:

- `security.W005` e `security.W021`: sobre a inclusão de subdomínios e a lista de *preload* do HSTS. Não ative essas opções em um subdomínio fornecido por terceiros (DuckDNS, Azure), pois elas afetam o domínio inteiro;
- `mail.E001`: o envio de email não foi configurado (veja a seção Email do [Tutorial 03](tutorial03.md#email-opcional)).

!!! warning "HSTS"
    Depois de alguns dias com tudo funcionando, aumente o `SECURE_HSTS_SECONDS` (ex. `31536000`, 1 ano). Não aumente antes: enquanto o tempo não expirar, o navegador recusa acessar o site sem HTTPS, mesmo que você desative o certificado.

## Solução de Problemas

### Onde ver os erros

=== "nginx na VM (Tutorial 03)"

    ```bash
    # Erros do certbot
    sudo tail -n 50 /var/log/letsencrypt/letsencrypt.log

    # Erros do nginx
    sudo tail /var/log/nginx/error.log

    # Erros do Django/Gunicorn
    sudo journalctl -u <projeto>_gunicorn.service -f
    ```

=== "Docker Compose (Tutorial 04)"

    ```bash
    # Erros do certbot
    sudo tail -n 50 /var/log/letsencrypt/letsencrypt.log

    # Erros do nginx da VM (proxy reverso e HTTPS)
    sudo tail /var/log/nginx/error.log

    # Erros do container nginx (estáticos)
    docker compose logs nginx

    # Erros do Django/Gunicorn
    docker compose logs web
    ```

### Erros comuns

| Erro | Caso | Causa provável |
|---|---|---|
| *certbot*: não encontra o site (*server block*) | Ambos | O `server_name` no nginx da VM não é igual ao domínio informado no `-d` |
| *certbot*: *Timeout* ou *Connection refused* na validação | Ambos | A porta 80 está bloqueada no *firewall* do provedor ou o domínio não aponta para a VM |
| *certbot*: *DNS problem: NXDOMAIN* | Ambos | O domínio foi digitado errado ou ainda não foi criado (DuckDNS ou rótulo DNS do Azure) |
| *certbot*: *too many failed authorizations* | Ambos | Limite de tentativas do Let's Encrypt. Aguarde 1 hora e corrija o problema antes de tentar de novo |
| nginx da VM não inicia: *Address already in use* | Docker | O container `nginx` ainda está usando a porta 80. Altere o `ports` para `"127.0.0.1:8080:80"`, execute `docker compose up -d` e depois `sudo systemctl restart nginx` |
| 502 Bad Gateway | Docker | O nginx da VM não consegue acessar o container. Verifique o `docker compose ps` e o `curl -I http://127.0.0.1:8080` |
| *ERR_TOO_MANY_REDIRECTS* depois de `USE_HTTPS=True` | Docker | O container `nginx` está sobrescrevendo o `X-Forwarded-Proto`. Faça a alteração do `map` no `nginx/nginx.conf` |
| 413 Request Entity Too Large | Docker | Falta o `client_max_body_size` no nginx da VM |
| Página de boas-vindas do nginx | Docker | O site padrão (`default`) ainda está ativo ou o site do projeto não foi ativado em `sites-enabled` |
| 400 Bad Request | Ambos | O domínio não está no `ALLOWED_HOSTS` do `.env` |
| Site não abre depois de religar a VM (Google Cloud) | Ambos | O IP mudou e o DuckDNS ainda não foi atualizado (veja o [Tutorial 05](tutorial05.md)) |
| HTTPS não abre, mas HTTP funciona | Ambos | A porta 443 não está liberada no provedor (**Permitir tráfego HTTPS** no Google Cloud, regra de entrada HTTPS no Azure) |
| Alerta de certificado inválido | Ambos | O acesso foi feito pelo IP, e não pelo domínio |
| `curl --unix-socket` do Tutorial 03 retorna 301 | VM | Esperado com `USE_HTTPS=True`: o Django redireciona para HTTPS |
