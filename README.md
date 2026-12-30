# BM-TG-Monitor

Aplicação web em Flask para acompanhar informações de talkgroups DMR a partir dos dados disponibilizados pelo BrandMeister.

## Funcionalidades

- Consulta dados de atividade no endpoint público do BrandMeister.
- Processa os registros recebidos e apresenta as informações pela interface web.
- Complementa cadastros de usuários DMR com dados da base RadioID, quando disponíveis.
- Mantém uma cópia local da base RadioID em `instance/users.json`.
- Tenta atualizar essa base ao iniciar e, em seguida, diariamente.
- Mantém a última cópia válida se o download ou a validação da nova base falhar.

A quantidade e a disponibilidade das informações dependem das fontes externas.

## Tecnologias

- Python 3
- Flask
- Gunicorn
- Requests
- ijson

As dependências estão listadas em `requirements.txt`.

## Executar localmente

Na raiz do repositório:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
gunicorn --bind 127.0.0.1:7861 app:app
```

A aplicação ficará disponível localmente na porta `7861`.

## Hospedagem atual

O projeto está hospedado na Orange Pi em `/opt/sites/bm_monitor`.

- O serviço systemd é `bm-monitor.service`.
- O Gunicorn atende em `127.0.0.1:7861`.
- O Nginx encaminha as solicitações para a aplicação.
- O Cloudflare Tunnel encaminha o hostname ao Nginx.
- Endereço público: <https://bm-tg-monitor.csvl.com.br/>

## Fontes de dados

- BrandMeister: `https://bm.dvbrazil.com.br/status/extra/heard.php`
- RadioID: `https://database.radioid.net/static/users.json`

A aplicação baixa a base RadioID de forma incremental para reduzir o uso de memória. A cópia local é mantida em `instance/users.json` e não deve ser publicada no repositório.

## Estrutura principal

- `app.py` — aplicação Flask, consulta e processamento dos dados.
- `wsgi.py` — ponto de entrada WSGI.
- `templates/` — modelos HTML da interface.
- `static/` — arquivos estáticos da interface.
- `requirements.txt` — dependências Python.
- `Procfile` — comando de inicialização com Gunicorn.
- `instance/users.json` — cópia local da base RadioID, obtida pela aplicação.

## Observações

- Não inclua credenciais, tokens ou outros segredos no código ou no repositório.
- A disponibilidade e o conteúdo dos dados dependem dos serviços externos.
- Para a hospedagem atual, o Nginx e o Cloudflare Tunnel encaminham o acesso público; a porta da aplicação não precisa ser exposta diretamente à internet.
