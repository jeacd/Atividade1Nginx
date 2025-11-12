# Teste de carga com ApacheBench

Guia de como fazer um teste de carga com ApacheBench

---

## 1. Instalar Dependências

```bash
apt-get update
apt-get install -y apache2-utils
```

---

## 2. Comando para teste de carga

```bash
ab -n 100000 -c 1000 http://HOST:PORTA/

-n é o número de requisições que serão feitas e -c o número de requisições simultâneas
```

---