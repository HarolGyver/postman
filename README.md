# Postman — GatoFlix Admin do Catálogo

Collection e environment sincronizados com o Postman (formato YAML v3) para testar localmente a API **Admin do Catálogo GatoFlix** com autenticação OAuth2/JWT via Keycloak.

## Estrutura

```text
postman/
├── collections/
│   └── GatoFlix — Admin do Catálogo/
│       ├── Auth/
│       ├── Categories/
│       ├── Genres/
│       ├── Cast Members/
│       ├── Videos/
│       └── Docs/
├── environments/
│   └── GatoFlix — Local (Development).environment.yaml
└── README.md
```

## Como usar localmente

1. No Postman, sincronize/importe o workspace local e selecione o environment **GatoFlix — Local (Development)** no canto superior direito.
2. Preencha `keycloak_password` (senha do usuário configurado em `keycloak_username`, ex.: `gemini` para `catalogo_admin` ou `categories` para `catalogo_categories`).
3. Suba o stack completo (MySQL, RabbitMQ, Keycloak e API) em `admin-do-catalogo-gatoflix`:
   ```bash
   cd ../admin-do-catalogo-gatoflix
   docker compose up -d --build
   ```
4. Ordem recomendada de execução (os scripts salvam o token e os IDs automaticamente no environment):
   - **Auth → Get Access Token (Keycloak)** (salva `{{access_token}}`, herdado como `Bearer Token` em toda a collection)
   - **Categories → Create Category** (salva `{{category_id}}`)
   - **Genres → Create Genre (without categories)** ou **Create Genre (with categories)** (salva `{{genre_id}}`)
   - **Cast Members → Create Cast Member (Actor/Director)** (salva `{{cast_member_id}}`)
   - **Videos → Create Video (partial JSON)** ou **Create Video (with medias)** (salva `{{video_id}}`)
   - **Videos → Upload Media (VIDEO / BANNER / THUMBNAIL)** — selecione um arquivo em `media_file` para testar o upload (o upload de `VIDEO` dispara o evento `video.created` no RabbitMQ em `http://localhost:15672`).
   - **Videos → Get Media (BANNER / THUMBNAIL / VIDEO)** — imagens retornam com `Content-Disposition: inline`, podendo ser visualizadas diretamente na aba **Preview** do Postman ou no navegador.
5. **Docs → OpenAPI JSON** consulta `http://localhost:8080/api/v3/api-docs` (Swagger UI em `http://localhost:8080/api/swagger-ui.html`, botão **Authorize** com Bearer JWT).
