# Finland Guide tekniikat – demo 20.12.2026
Live demo: https://jarkkot-sudo.github.io/finland-guide-tech-demo/ (Astro+Pagefind+GitHub Actions+GitHub Pages)
20 kierrosta: https://jarkkot-sudo.github.io/finland-guide-tech-demo/rounds/
Ei tuotannon DNS-muutosta, ei maksukorttia, ei sopimuksia, ei datan poistoa. Rollback: GitHub Pages deployment historia / repo commit palautus; tuotanto koskematon.

## Config-snippetit (tili/palvelin estää live-käytön)
- Cloudflare Pages / Workers: wrangler.toml name=finland-guide-demo, pages_build_output_dir=dist; worker fetch handler. Deploy vaatii Cloudflare-tilin.
- Netlify: netlify.toml [build] command=npm run build, publish=dist. Drop vaati kirjautumisen.
- Vercel: vercel.json buildCommand npm run build, outputDirectory dist. Tili vaaditaan.
- GitLab Pages: .gitlab-ci.yml pages job, artifacts public. GitLab-tili vaaditaan.
- Surge: surge dist/ vaatii tilin/CLI. tiiny.host Paste HTML käytetty demohubina.
- Hugo: hugo.toml baseURL, theme. Eleventy: eleventy.config.js input src output dist. Next: output export. Nuxt: ssr false, nitro preset static. Astro valittu ja LIVE.
- TinaCMS: tina/config.ts, vaatii Tina Cloud / GitHub OAuth. Decap LIVE UI /admin/, OAuth-proxy puuttuu.
- Supabase/Firebase/Appwrite pilvi, Resend/Brevo, Buttondown/MailerLite, Cal.com, Typeform/Tally julkaisu, Airtable, Retool, Webflow/Framer/Wix, Fly/Render/Railway, Deno Deploy: tili vaaditaan, ei keksitty tunnuksia.
- SFTP/rsync cron: rsync -avz --delete dist/ user@host:/path/test/ + crontab; avaimet/host puuttuvat, Crazy Domains bottitarkistus esti.
- rclone S3: rclone sync dist remote:bucket/test (R2/B2/Wasabi/MinIO); avaimet puuttuvat.
- Restic/Backrest: restic backup dist --repo s3:...; kohde/avaimet puuttuvat.
- CrewAI/AutoGen/Temporal/Prefect/Langflow: Python/compose-ohje; API-avaimet/palvelin puuttuvat.
- IPFS: gateway-luku todistettu, pinnaus vaatii tilin/palvelimen.
- CDN: jsDelivr GitHub-tiedosto + GitHub Pages; tuotannon CDN vaatii DNS-luvan.
- Matomo/Umami/Plausible, EspoCRM, Strapi/Directus/Payload, n8n, Ghost, Baserow/NocoDB, Appsmith/Budibase, PocketBase, Keycloak/Authentik, MinIO, Listmonk, Formbricks, Chatwoot, Mautic, Qdrant/Weaviate/Chroma, Langfuse, LiteLLM, OpenWebUI/LibreChat, Flowise, RabbitMQ/NATS, Grafana+Prometheus, Sentry/Uptime Kuma, Meilisearch/Typesense, Kirby/Grav/Statamic, WP Multisite: docker-compose.yml profiilit, ei ajettu selaimessa, palvelin puuttuu.
