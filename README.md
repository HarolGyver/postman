# Postman — GatoFlix Admin do Catálogo

Arquivos prontos para importação no Postman (fora do repositório Git do projeto).

## Estrutura

```text
postman/
├── collections/
│   └── gatoflix-admin-catalogo.postman_collection.json
├── environments/
│   └── gatoflix-local.postman_environment.json
└── README.md
```

## Como importar e usar

1. Abra o **Postman** e clique em **Import**.
2. Importe os dois arquivos:
   - `collections/gatoflix-admin-catalogo.postman_collection.json`
   - `environments/gatoflix-local.postman_environment.json`
3. No canto superior direito do Postman, selecione o environment **GatoFlix — Local (Development)**.
4. Garanta que o MySQL e a aplicação estejam rodando localmente:
   ```bash
   cd ../admin-do-catalogo-gatoflix
   docker compose up -d
   ./gradlew :infrastructure:bootRun --args='--spring.profiles.active=development'
   ```
5. Execute **Categories → Create Category** primeiro: o script da requisição salva automaticamente o `id` retornado na variável `{{category_id}}`, que já é reutilizada em **Get/Update/Delete Category** e em **Genres → Create Genre (with categories)**.
6. Da mesma forma, **Create Genre** salva automaticamente o `id` em `{{genre_id}}` e **Create Cast Member** salva automaticamente o `id` em `{{cast_member_id}}`.
