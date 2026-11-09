# Ambientes

## Homologação

Publicada automaticamente a cada merge na branch `staging`. Usa banco e armazenamento próprios, separados dos de produção, e **só dados fictícios**. É onde acontece a demo da Sprint Review.

| Peça | Endereço |
| --- | --- |
| Site | <https://ecosol-frontend.vercel.app> |
| API | <https://ecosol-backend-homolog.onrender.com/api/> |
| Área administrativa | <https://ecosol-backend-homolog.onrender.com/admin/> |

Limites do plano gratuito:

- O backend no Render **dorme depois de 15 minutos** sem acesso e leva cerca de 1 minuto para acordar. Abra o site alguns minutos antes da Sprint Review.
- O projeto do Supabase é **pausado depois de 7 dias** sem uso. Reativar é um clique no painel.
- O site de homologação não é indexado pelos buscadores, de propósito.

## Ambiente local (Docker)

Requisitos: Docker Desktop (ou Docker Engine com Compose 2.20 ou superior).

Estrutura de pastas esperada:

```text
ecosol-fullstack/
├── apps/
│   ├── ecosol-backend/
│   └── ecosol-frontend/
└── ecosol-infra/
```

Dentro de `ecosol-infra`:

```bash
git clone https://github.com/Plataforma-Ecosol/ecosol-backend  ../apps/ecosol-backend
git clone https://github.com/Plataforma-Ecosol/ecosol-frontend ../apps/ecosol-frontend
docker compose up --build
```

| Serviço | Endereço |
| --- | --- |
| Site | <http://localhost:3000> |
| API | <http://localhost:8001/api/coletivos/> |
| Área administrativa | <http://localhost:8001/admin/> |

Primeira conta de administrador:

```bash
docker compose exec backend python manage.py createsuperuser
```

O ambiente local **não toca o Supabase**. O banco é um PostgreSQL em container e o `.env` da máquina é ignorado dentro dos containers. Os testes do backend rodam dentro do container; rodar o `pytest` direto da máquina exige apontar explicitamente para o banco local.

Para trabalhar só no backend, há um compose próprio em `ecosol-backend/infra`. Detalhes nos READMEs de [ecosol-infra](https://github.com/Plataforma-Ecosol/ecosol-infra) e [ecosol-backend](https://github.com/Plataforma-Ecosol/ecosol-backend).
