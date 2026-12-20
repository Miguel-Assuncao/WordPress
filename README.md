# WordPress — CV Pessoal (Ficha Laboratorial nº 6 - Parte C)

- **Aluno:** Miguel Assunção (nº 130501)
- **Unidade Curricular:** Engenharia de Software (ISCTE-IUL, 2026/2027)

## Credenciais e Portas

| Campo | Valor |
| :--- | :--- |
| **Porta do WordPress** | `80` (`http://localhost`) |
| **Consola de Administração (`wp-admin`)** | `http://localhost/wp-admin/` |
| **Utilizador `wp-admin`** | `miguel_admin` |
| **Password `wp-admin`** | `MiguelWP2026!` |
| **PhpMyAdmin** | `http://localhost:8081/` (porta `8081`) |
| **Utilizador MySQL / PhpMyAdmin** | `root` |
| **Password MySQL (`MYSQL_ROOT_PASSWORD`)** | `root_es_lab6_2026` |

## Estrutura do Repositório `WordPress`

```text
WordPress/
├── docker-compose.yml
├── db/
│   └── backup.sql       # mysqldump da base de dados wordpress (12 tabelas + página CV)
├── wp-content/          # temas, plugins e uploads copiados do contentor
└── README.md            # porta, utilizador e password do wp-admin
```

## Como executar localmente

1. Garantir que o **Docker Desktop** está em execução.
2. Iniciar os 3 contentores (WordPress, MySQL 8 e PhpMyAdmin):
   ```bash
   docker compose up -d
   ```
3. Aceder ao site em `http://localhost`, à consola de administração em `http://localhost/wp-admin/` e ao PhpMyAdmin em `http://localhost:8081/`.
