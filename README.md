# README – Configuração do Nginx com Proxy Reverso e SSL (Certbot)

Este guia descreve, passo a passo, como configurar o **Nginx** utilizando o padrão `sites-available` / `sites-enabled`, testar e reiniciar o serviço, remover configurações e instalar o **Certbot** para HTTPS com Let's Encrypt.

⚠️ **Todos os exemplos abaixo são genéricos**, usando domínios fictícios como `example.com` e `app.example.com`.

---

## 📦 1. Instalação do Nginx

```bash
sudo apt update
sudo apt install -y nginx
```

Verifique se o serviço está ativo:

```bash
systemctl status nginx
```

---

## 📁 2. Estrutura padrão do Nginx

```text
/etc/nginx/
├── nginx.conf
├── sites-available/
│   └── example.com.conf
├── sites-enabled/
│   └── example.com.conf -> ../sites-available/example.com.conf
└── snippets/
```

* **sites-available**: arquivos de configuração
* **sites-enabled**: links simbólicos dos sites ativos

---

## 📝 3. Criar arquivo de configuração em `sites-available`

```bash
sudo nano /etc/nginx/sites-available/app.example.com.conf
```

### 🔹 Exemplo – Domínio principal com proxy e redirects

```nginx
########################################
# HTTPS - example.com (principal)
########################################
server {
    listen 443 ssl;
    listen [::]:443 ssl;

    server_name example.com www.example.com;

    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    ####################################
    # Site principal
    ####################################
    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    ####################################
    # Redirects legados → subdomínios
    ####################################
    location ~ ^/app/?(.*)$ {
        rewrite ^/app/?(.*)$ https://app.example.com/$1 permanent;
    }

    location ~ ^/admin/?(.*)$ {
        rewrite ^/admin/?(.*)$ https://admin.example.com/$1 permanent;
    }
}

########################################
# HTTP → HTTPS
########################################
server {
    listen 80;
    listen [::]:80;

    server_name example.com www.example.com;

    return 301 https://$host$request_uri;
}
```

### 🔹 Exemplo – Subdomínio com proxy reverso para uma porta local

```nginx
# HTTP (porta 80) → redireciona para HTTPS
server {
    listen 80;
    listen [::]:80;

    server_name app.example.com;

    return 301 https://$host$request_uri;
}

# HTTPS (porta 443)
server {
    listen 443 ssl;
    listen [::]:443 ssl;

    server_name app.example.com;

    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    location / {
        proxy_pass http://127.0.0.1:8501;

        # Headers essenciais para proxy reverso
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_redirect off;
    }
}
```

---

## 🔗 4. Criar link simbólico para `sites-enabled`

```bash
sudo ln -s /etc/nginx/sites-available/app.example.com.conf \
           /etc/nginx/sites-enabled/
```

---

## ✅ 5. Testar a configuração do Nginx

```bash
sudo nginx -t
```

Saída esperada:

```text
syntax is ok
test is successful
```

---

## 🔄 6. Recarregar ou reiniciar o Nginx

### Recarregar (recomendado)

```bash
sudo systemctl reload nginx
```

### Reiniciar (se necessário)

```bash
sudo systemctl restart nginx
```

---

## ❌ 7. Remover um site configurado

### 1️⃣ Remover o link simbólico

```bash
sudo rm /etc/nginx/sites-enabled/app.example.com.conf
```

### 2️⃣ (Opcional) Remover o arquivo de configuração

```bash
sudo rm /etc/nginx/sites-available/app.example.com.conf
```

### 3️⃣ Testar e recarregar

```bash
sudo nginx -t
sudo systemctl reload nginx
```

---

## 🔐 8. Instalação do Certbot (Let's Encrypt)

```bash
sudo apt install -y certbot python3-certbot-nginx
```

### Gerar certificado SSL – domínio principal

```bash
sudo certbot --nginx -d example.com -d www.example.com
```

### Gerar certificado SSL – subdomínio

```bash
sudo certbot --nginx -d app.example.com
```

---

## ♻️ 9. Renovação automática dos certificados

```bash
sudo certbot renew --dry-run
```

---

## 📌 Boas práticas

* Um arquivo `.conf` por domínio ou subdomínio
* Nunca editar arquivos diretamente em `sites-enabled`
* Sempre rodar `nginx -t` antes de `reload`
* Preferir `reload` ao invés de `restart`
* Versionar configurações (Git)

---

## 📚 Referências

* [https://nginx.org/en/docs/](https://nginx.org/en/docs/)
* [https://certbot.eff.org/](https://certbot.eff.org/)

---


