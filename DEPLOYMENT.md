# Guia de Deploy na VPS

Para rodar a Evolution API na sua VPS e integrar com outros projetos, siga este guia.

## 1. Transferência de Arquivos para a VPS

Você pode usar o Git ou SCP para mover a pasta `EvolutionAPI` para o servidor:
```bash
scp -r ./EvolutionAPI usuario@seu-ip-da-vps:/home/usuario/
```

## 2. Configurações Necessárias no `.env`

No servidor, edite o arquivo `.env`:
1. **`SERVER_URL`**: Altere para o seu domínio ou IP público (ex: `https://api.seudominio.com`).
2. **`AUTHENTICATION_API_KEY`**: Gere uma nova chave segura.
3. **`CORS_ORIGIN`**: Se o seu outro projeto estiver em outro domínio, adicione-o aqui ou mantenha `*`.

## 3. Proxy Reverso (Nginx) - SSL Recomendado

É altamente recomendado usar Nginx para expor a API via HTTPS (Porta 443).

Exemplo de configuração Nginx (`/etc/nginx/sites-available/evolution`):
```nginx
server {
    server_name api.seudominio.com;

    location / {
        proxy_pass http://localhost:8027;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```
Use o **Certbot** para gerar o SSL gratuitamente: `sudo certbot --nginx`.

## 4. Integração com Outros Projetos

Para integrar com seu outro projeto (Django, Node, etc.), use a URL da API e a `apikey`:

**Exemplo em Python (Django):**
```python
import requests

url = "https://api.seudominio.com/instance/create"
headers = {
    "apikey": "sua-chave-segura",
    "Content-Type": "application/json"
}
payload = {
    "instanceName": "pessoal",
    "token": "seu-token-opcional",
    "qrcode": True
}

response = requests.post(url, json=payload, headers=headers)
print(response.json())
```

## 5. Firewall (UFW)

Certifique-se de que as portas necessárias estão abertas:
```bash
sudo ufw allow 80
sudo ufw allow 443
# Se não usar proxy reverso, abra a 8027:
sudo ufw allow 8027
```
