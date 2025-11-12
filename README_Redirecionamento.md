# Corrigindo erro de rota do nginx com aplicação react em docker

Tutorial para corrigir erro 404 ao tentar acessar rotas de uma aplicação react rodando em container nginx

---

## 1. Instalar dependências

```bash
sudo apt update
sudo apt install docker.io docker-compose
```

---

## 2. Criar container com nginx ligado a build react

Criar build:

```bash
npm run build
```

Cria container e conectar a build no nginx:
```
sudo docker run -it --name cafeteriaweb \
  -p 80:80 \
  -v home/user/Documents/cafeteria-web/build:/usr/share/nginx/html \
  nginx:1.29.3-alpine
```

---

## 3. Acessar arquivo de configuração do ngix

Entrar no container:

```bash
sudo docker exec -it containerID sh
```

Acessar arquivo:

```bash
nano /etc/nginx/conf.d/default.conf
```

---

## 4. Corrigir erro de rotas

Adicione o try_files no campo location:

```bash
location / {
        root   /usr/share/nginx/html;
        try_files $uri $uri/ /index.html;
}
```

---

## 5. Testar configuração

```bash
sudo nginx -t
```

---

## 6. Reiniciar

```bash
nginx -s reload
```

---
