# 🌱 Alimento Conecta

Plataforma web que conecta **estabelecimentos com alimentos excedentes** (restaurantes, supermercados, padarias…) a **instituições de caridade e pessoas que precisam de ajuda**, para que o que seria descartado vire refeição.

> Projeto de impacto social, pronto para demonstração. Os dados de exemplo são **fictícios**.

## Tecnologias

| Camada | Escolha |
|---|---|
| Frontend | React 18 + Vite, Tailwind CSS, React Router, lucide-react |
| Backend | Node.js 20+ (Express), validação com Zod |
| Banco de dados | PostgreSQL 13+ (local **ou Supabase**, via `DATABASE_URL`) |
| Autenticação | E-mail e senha (bcrypt) + JWT em cookie `httpOnly` |
| Imagens | Upload com Multer (disco local — veja "Integrações externas") |

## Estrutura

```
alimento-conecta/
├── server/
│   ├── src/
│   │   ├── schema.sql        # tabelas, índices, regras e gatilho de validade
│   │   ├── db.js             # conexão, transações, migração
│   │   ├── auth.js           # cadastro, login, perfil, middlewares
│   │   ├── donations.js      # CRUD de doações, busca, filtros, upload
│   │   ├── reservations.js   # reservar, cancelar, concluir
│   │   ├── dashboard.js      # indicadores públicos e painéis
│   │   ├── app.js / index.js # Express (segurança) e inicialização
│   │   └── seed.js           # dados fictícios
│   ├── test/api.test.js      # 10 testes automatizados da API
│   └── uploads/              # imagens enviadas
└── client/src/
    ├── pages/                # Home, Auth, Browse, DonationDetail, DonationForm, Dashboard, Profile
    ├── components/           # Layout, Logo, DonationCard, ui (botões, campos, avisos)
    └── lib/                  # api, auth, formatação
```

## Instalação e execução

Requisitos: **Node.js 20.12+** e **PostgreSQL** (ou um projeto Supabase).

```bash
# 1) Banco de dados local (exemplo)
createuser -P alimento            # senha: alimento
createdb -O alimento alimento_conecta
#    Com Supabase: copie a "Connection string" em Project Settings > Database
#    e use PGSSL=true.

# 2) Dependências
npm run install:all

# 3) Configuração do servidor
cp server/.env.example server/.env      # ajuste DATABASE_URL e JWT_SECRET

# 4) Tabelas + dados de demonstração
npm run seed

# 5a) MODO DESENVOLVIMENTO (dois terminais)
npm run dev:server        # API em http://localhost:3001
npm run dev:client        # Site em http://localhost:5173

# 5b) MODO PRODUÇÃO / FEIRA (um só processo)
npm run build
NODE_ENV=production JWT_SECRET=<segredo-forte> npm start    # tudo em http://localhost:3001
```

> O servidor carrega `server/.env` automaticamente (Node 20.12+). Variáveis já definidas no terminal têm prioridade.

### Contas de demonstração (senha: `demo1234`)

| Perfil | E-mails |
|---|---|
| Doador | `padaria@demo.com`, `mercado@demo.com`, `restaurante@demo.com`, `feira@demo.com` |
| Beneficiário | `ong@demo.com`, `pessoa@demo.com`, `lar@demo.com` |

`ong@demo.com` já tem uma reserva ativa de `padaria@demo.com`, ótima para demonstrar o fluxo "confirmar entrega".

### Roteiro sugerido de apresentação
1. Página inicial → indicadores → **Quero receber** → buscar "pão" e filtrar por cidade.
2. Entrar como `ong@demo.com` → reservar um alimento → ver o status no painel.
3. Entrar como `padaria@demo.com` → ver a reserva → **Confirmar entrega** → histórico e indicadores atualizados.
4. Cadastrar uma nova doação (tente uma validade vencida: o sistema bloqueia).

## Funcionalidades

- **Cadastro/login/logout**, perfis *doador* e *beneficiário*, perfil editável com cidade/UF.
- **Doador:** cadastra alimento (nome, descrição, categoria, quantidade, validade, endereço, horário de retirada, foto), edita e remove anúncios, confirma entrega ou cancela reservas.
- **Beneficiário:** vê todos os alimentos disponíveis, busca por nome/categoria (sem diferenciar acentos), filtra por cidade/bairro, vê detalhes, reserva e acompanha o status (reserva ativa / concluída / cancelada).
- **Painel:** doações anunciadas, concluídas, disponíveis, aguardando retirada, total entregue por unidade e histórico (doado/recebido).
- **Indicadores públicos** na página inicial, calculados do banco.

## Regras de negócio e segurança

- **Sem reservas duplicadas:** a reserva é atômica (`UPDATE … WHERE status='disponivel'`) e o banco tem um **índice único parcial** que impede duas reservas ativas para a mesma doação. Testado com requisições simultâneas.
- **Sem alimento vencido:** validado no formulário, na API **e** por gatilho no PostgreSQL. A retirada também precisa ocorrer até a validade e não pode estar no passado. Doações vencidas ou fora do horário saem da vitrine automaticamente.
- Limite de **5 reservas ativas** por beneficiário (evita acumular alimentos).
- Cancelar uma reserva devolve a doação à vitrine, se ainda estiver no prazo.
- Doação reservada/concluída não pode ser editada ou removida; concluídas ficam no histórico.
- **Proteção de dados:** senhas com bcrypt (custo 12) e nunca retornadas; sessão em cookie `httpOnly` + `SameSite=Lax` (+ `Secure` em produção) e checagem de `Origin`; consultas parametrizadas; limite de tentativas de login; cabeçalhos de segurança (Helmet/CSP); upload restrito a JPG/PNG/WebP até 4 MB com nome aleatório; **endereço exato só aparece para usuários logados** e **telefones só para as duas partes de uma reserva**; checagem de dono/perfil em toda rota.

## Testes

```bash
npm test      # 10 testes de API (cadastro, permissões, validade, upload, busca, reservas simultâneas, painel…)
```

Também foi feito um teste de ponta a ponta em navegador real (cadastro → doação com foto → reserva → bloqueio do segundo beneficiário → confirmação de entrega → histórico → celular), sem erros de console.

## ⚠️ O que ainda depende de integração externa

| Item | Situação atual | Para produção |
|---|---|---|
| **Armazenamento de imagens** | Salvas na pasta `server/uploads` | Em hospedagens com disco efêmero, use **Supabase Storage / S3 / Cloudinary** (troque o `multer` em `donations.js`) |
| **Mapa e distância por GPS** | Filtro por texto (cidade/bairro) | Geocodificação e mapa exigem API externa (Google Maps, Mapbox…) |
| **Notificações** (e-mail/SMS/WhatsApp) | Não implementadas; o contato é mostrado na tela às partes da reserva | Provedor como SendGrid, Twilio ou WhatsApp Business |
| **Recuperação de senha por e-mail** | Não implementada | Requer envio de e-mail |
| **Verificação de CNPJ / instituições** | Cadastro sem verificação documental | Consulta à Receita Federal ou aprovação manual |
| **Supabase Auth** | Autenticação própria (JWT) | Opcional; o banco já é compatível com Supabase Postgres |
| **Hospedagem** | Execução local | Render, Railway, Fly.io etc. (com `NODE_ENV=production` e HTTPS) |

## Licença
Uso livre para fins educacionais e de impacto social.
