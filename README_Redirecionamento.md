# Corrigindo erro de rota do nginx com aplicação react em docker

Tutorial para corrigir erro 404 ao tentar acessar rotas de uma aplicação react rodando em container nginx

---

## 1. Acessar arquivo de configuração do ngix

```bash
sudo nano /etc/nginx/conf.d/default.conf
```

---

## 2. Editar campo location

Adicione o try_files:

```bash
location / {
        root   /usr/share/nginx/html;
        try_files $uri $uri/ /index.html;
}
```
Agora é só reiniciar o container

---