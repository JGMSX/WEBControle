# WEBCONTROLE

Plataforma configurável por JSON para apresentação institucional e gestão operacional de prestadores de serviço — iniciando por **landing page estática** e estruturada para evoluir na camada de gestão comercial, operacional e financeira.

> **Repositório modelo (template):** não contém dados reais de clientes, mídias proprietárias ou credenciais. Cada cliente utiliza um repositório **privado** próprio derivado deste modelo (*Use this template*), sem expor rotas ou recursos administrativos na navegação pública.

---

## Visão geral

O projeto entrega um gerador estático orientado por configuração que compila templates HTML, CSS e JavaScript em `dist/` a partir de camadas de configuração (`_base.json`, segmentos e `site.config.json`), validadas por esquema JSON e verificadas por rotinas automáticas antes do deploy.

A proposta de engenharia prioriza operação ágil e previsibilidade técnica:
- **Build estático em Node.js:** compilação em `dist/` via `scripts/build.mjs` (sem dependências externas de build), servidor local em `scripts/servir.mjs` e suíte de testes em `scripts/testar.mjs`.
- **Configuração por camadas e schema:** precedência de `_base.json` → segmento (`barbearia`, `lava-rapido`, `generico`) → `site.config.json`, com autocompletar e validação via `config/site.config.schema.json`.
- **Validação preventiva de qualidade e mídia:** detecção de valores de exemplo não substituídos, formato de WhatsApp, arquivos ausentes, peso de imagens e metadados EXIF/GPS durante o build, incluindo modo estrito (`--strict`).
- **Segurança e privacidade por padrão:** headers HTTP em `netlify.toml` (CSP, HSTS, `nosniff`, `X-Frame-Options`, `COOP` e `Permissions-Policy`), formulário com honeypot e fallback para WhatsApp, aviso LGPD, `privacidade.html` e carregamento sob demanda do mapa.
- **Automação e arquitetura modular:** workflow em `.github/workflows/build.yml` a cada push, separando a camada estática (`src/`) da estrutura reservada de aplicação e dados (`backend/`) e da documentação técnica (`docs/`).

---

## Diretrizes de domínio e arquitetura

A especificação do sistema orienta a evolução da plataforma com foco em clareza operacional, precisão numérica e rastreabilidade:

- **Operação:** cadastros de clientes, produtos, serviços, materiais e fornecedores são reutilizáveis e opcionais durante registros rápidos (como vendas sem cliente vinculado ou compras/serviços com criação pontual), preservando valores históricos já confirmados.
- **Agenda e status de pagamento independentes:** visualização em calendário (dia, semana e mês) separando estado do atendimento (agendado, confirmado, em atendimento, concluído, cancelado, não compareceu) e situação do pagamento (pago/OK, parcial com saldo restante, pendente ou cancelado/estornado), sem depender apenas de cor.
- **Precisão financeira e contábil:** distinção explícita entre faturamento, recebimentos, custos, despesas, investimentos e saldo pendente, com uso de representação decimal exata (evitando ponto flutuante binário para valores monetários), duas casas decimais em reais e trilha de auditoria para alterações e estornos.
- **Camadas previstas de evolução:** apresentação estática em HTML5, CSS3 e JavaScript; evolução planejada para front-end em React (ou equivalente), back-end com API REST, autenticação e autorização (ex.: Java/Spring Boot com Spring Security) e persistência relacional em PostgreSQL ou MySQL.

---

## Estrutura do repositório

```text
config/                     # esquemas JSON, padrões por segmento e configuração do negócio
exemplos/                   # configurações fictícias para demonstração (barbearia, lava-rapido)
src/                        # templates HTML (index, 404, obrigado, privacidade), CSS e JS
scripts/                    # build.mjs, servir.mjs e testar.mjs
backend/                    # estrutura reservada para API, autenticação, regras de negócio e dados
docs/                       # especificação, roadmap, modelo de dados, segurança e decisões
.github/workflows/build.yml # validação automatizada no GitHub a cada push
netlify.toml                # configuração de build, rotas e headers de segurança