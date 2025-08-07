# Projeto: Digital Sentinel

## 📋 Resumo do Projeto

**Objetivo:** Desenvolver um site educacional similar ao onovoinvestigador.com, focado em cursos de investigação digital, com painel administrativo completo para gestão de conteúdo dinâmico.

**Tipo:** Landing Page + Sistema de Gestão de Cursos + Painel Administrativo

---

## 🛠️ Stack Tecnológica

### **Frontend & Backend**
- **Framework:** Next.js 14+ (App Router)
- **Runtime:** Node.js 20.17.0 (LTS)
- **Package Manager:** pnpm 9.12.0 (preferencial) ou npm 10.8.3
- **Linguagem:** TypeScript/JavaScript

### **Estilização**
- **CSS Framework:** Tailwind CSS 3.4+
- **Componentes:** Shadcn/ui + Radix UI
- **Ícones:** Lucide React

### **Banco de Dados & Backend**
- **Database:** Supabase (PostgreSQL)
- **ORM:** Supabase Client SDK
- **Autenticação:** Supabase Auth
- **Storage:** Supabase Storage (imagens/arquivos)

### **Deploy & Infraestrutura**
- **Hosting:** Vercel
- **CDN:** Vercel Edge Network
- **Domínio:** Gerenciado via Vercel
- **SSL:** Automático via Vercel

### **Desenvolvimento**
- **OS:** macOS Sonoma 14.7 / Ventura 13.7
- **Editor:** VS Code 1.95.0+
- **Version Control:** Git 2.46.0+
- **Package Manager:** Homebrew 4.4.0+
- **Node Manager:** nvm 0.39.7

---

## 🗄️ Arquitetura do Banco de Dados

### **Schema Supabase (PostgreSQL)**

```sql
-- Tabela de Cursos/Produtos
CREATE TABLE cursos (
  id BIGSERIAL PRIMARY KEY,
  titulo VARCHAR(255) NOT NULL,
  descricao TEXT,
  descricao_curta VARCHAR(500),
  preco DECIMAL(10,2) NOT NULL,
  preco_promocional DECIMAL(10,2),
  imagem_url TEXT,
  video_url TEXT,
  status VARCHAR(20) DEFAULT 'ativo' CHECK (status IN ('ativo', 'inativo', 'rascunho')),
  categoria VARCHAR(100),
  features JSONB DEFAULT '[]',
  carga_horaria INTEGER,
  ordem INTEGER DEFAULT 0,
  badge VARCHAR(50),
  icon VARCHAR(10),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Tabela de Depoimentos
CREATE TABLE depoimentos (
  id BIGSERIAL PRIMARY KEY,
  nome VARCHAR(255) NOT NULL,
  profissao VARCHAR(255),
  empresa VARCHAR(255),
  depoimento TEXT NOT NULL,
  foto_url TEXT,
  rating INTEGER DEFAULT 5 CHECK (rating >= 1 AND rating <= 5),
  ativo BOOLEAN DEFAULT true,
  destaque BOOLEAN DEFAULT false,
  ordem INTEGER DEFAULT 0,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Tabela de FAQ
CREATE TABLE faq (
  id BIGSERIAL PRIMARY KEY,
  pergunta TEXT NOT NULL,
  resposta TEXT NOT NULL,
  categoria VARCHAR(100) DEFAULT 'geral',
  ativo BOOLEAN DEFAULT true,
  ordem INTEGER DEFAULT 0,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Tabela de Configurações Gerais
CREATE TABLE configuracoes (
  id BIGSERIAL PRIMARY KEY,
  chave VARCHAR(100) UNIQUE NOT NULL,
  valor TEXT,
  tipo VARCHAR(20) DEFAULT 'text' CHECK (tipo IN ('text', 'number', 'boolean', 'json', 'url')),
  descricao TEXT,
  grupo VARCHAR(50) DEFAULT 'geral',
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Tabela de Leads/Contatos
CREATE TABLE leads (
  id BIGSERIAL PRIMARY KEY,
  nome VARCHAR(255) NOT NULL,
  email VARCHAR(255) NOT NULL,
  telefone VARCHAR(20),
  interesse VARCHAR(100),
  mensagem TEXT,
  status VARCHAR(20) DEFAULT 'novo' CHECK (status IN ('novo', 'contatado', 'convertido', 'perdido')),
  utm_source VARCHAR(100),
  utm_medium VARCHAR(100),
  utm_campaign VARCHAR(100),
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Índices para Performance
CREATE INDEX idx_cursos_status ON cursos(status);
CREATE INDEX idx_cursos_ordem ON cursos(ordem);
CREATE INDEX idx_depoimentos_ativo ON depoimentos(ativo);
CREATE INDEX idx_depoimentos_destaque ON depoimentos(destaque);
CREATE INDEX idx_faq_ativo ON faq(ativo);
CREATE INDEX idx_faq_categoria ON faq(categoria);
CREATE INDEX idx_configuracoes_chave ON configuracoes(chave);
CREATE INDEX idx_leads_status ON leads(status);
CREATE INDEX idx_leads_email ON leads(email);

-- RLS (Row Level Security) - Opcional para maior segurança
ALTER TABLE cursos ENABLE ROW LEVEL SECURITY;
ALTER TABLE depoimentos ENABLE ROW LEVEL SECURITY;
ALTER TABLE faq ENABLE ROW LEVEL SECURITY;
ALTER TABLE configuracoes ENABLE ROW LEVEL SECURITY;

-- Políticas de Acesso Público (Leitura)
CREATE POLICY "Cursos são públicos" ON cursos FOR SELECT USING (status = 'ativo');
CREATE POLICY "Depoimentos são públicos" ON depoimentos FOR SELECT USING (ativo = true);
CREATE POLICY "FAQ é público" ON faq FOR SELECT USING (ativo = true);
```

---

## 📁 Estrutura de Diretórios

```
📁 digital-sentinel/
├── 📁 app/
│   ├── 📁 (public)/              # Rotas públicas (site)
│   │   ├── page.tsx              # Homepage
│   │   ├── layout.tsx            # Layout público
│   │   ├── 📁 cursos/
│   │   │   ├── page.tsx          # Lista de cursos
│   │   │   └── 📁 [slug]/
│   │   │       └── page.tsx      # Página individual do curso
│   │   ├── 📁 sobre/
│   │   │   └── page.tsx          # Página sobre
│   │   └── 📁 contato/
│   │       └── page.tsx          # Página de contato
│   ├── 📁 admin/                 # Painel administrativo
│   │   ├── layout.tsx            # Layout admin
│   │   ├── page.tsx              # Dashboard
│   │   ├── 📁 cursos/
│   │   │   ├── page.tsx          # Gestão de cursos
│   │   │   ├── 📁 novo/
│   │   │   │   └── page.tsx      # Criar curso
│   │   │   └── 📁 [id]/
│   │   │       └── page.tsx      # Editar curso
│   │   ├── 📁 depoimentos/
│   │   │   ├── page.tsx          # Gestão de depoimentos
│   │   │   └── 📁 novo/
│   │   │       └── page.tsx      # Criar depoimento
│   │   ├── 📁 faq/
│   │   │   ├── page.tsx          # Gestão de FAQ
│   │   │   └── 📁 novo/
│   │   │       └── page.tsx      # Criar FAQ
│   │   ├── 📁 leads/
│   │   │   └── page.tsx          # Gestão de leads
│   │   └── 📁 configuracoes/
│   │       └── page.tsx          # Configurações gerais
│   ├── 📁 api/                   # API Routes
│   │   ├── 📁 cursos/
│   │   │   ├── route.ts          # GET/POST cursos
│   │   │   └── 📁 [id]/
│   │   │       └── route.ts      # PUT/DELETE curso específico
│   │   ├── 📁 depoimentos/
│   │   │   └── route.ts          # CRUD depoimentos
│   │   ├── 📁 faq/
│   │   │   └── route.ts          # CRUD FAQ
│   │   ├── 📁 leads/
│   │   │   └── route.ts          # Captura de leads
│   │   └── 📁 upload/
│   │       └── route.ts          # Upload de imagens
│   ├── globals.css               # Estilos globais + Tailwind
│   └── layout.tsx                # Root layout
├── 📁 components/
│   ├── 📁 ui/                    # Componentes base (Shadcn)
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── input.tsx
│   │   ├── textarea.tsx
│   │   ├── dialog.tsx
│   │   ├── badge.tsx
│   │   ├── accordion.tsx
│   │   └── ...
│   ├── 📁 public/                # Componentes do site público
│   │   ├── Header.tsx
│   │   ├── Footer.tsx
│   │   ├── HeroSection.tsx
│   │   ├── ServicesSection.tsx
│   │   ├── TestimonialsSection.tsx
│   │   ├── FAQSection.tsx
│   │   ├── ContactForm.tsx
│   │   └── CourseCard.tsx
│   └── 📁 admin/                 # Componentes do admin
│       ├── AdminSidebar.tsx
│       ├── AdminHeader.tsx
│       ├── StatsCards.tsx
│       ├── CursosTable.tsx
│       ├── DepoimentosTable.tsx
│       ├── FAQTable.tsx
│       ├── LeadsTable.tsx
│       ├── CursoForm.tsx
│       ├── DepoimentoForm.tsx
│       ├── FAQForm.tsx
│       └── ImageUpload.tsx
├── 📁 lib/
│   ├── supabase.ts               # Cliente Supabase
│   ├── types.ts                  # TypeScript interfaces
│   ├── utils.ts                  # Utilitários gerais
│   ├── validations.ts            # Schemas de validação (Zod)
│   └── 📁 api/                   # Funções de API
│       ├── cursos.ts
│       ├── depoimentos.ts
│       ├── faq.ts
│       ├── leads.ts
│       └── configuracoes.ts
├── 📁 hooks/                     # Custom React hooks
│   ├── use-cursos.ts
│   ├── use-depoimentos.ts
│   ├── use-faq.ts
│   └── use-admin-auth.ts
├── 📁 public/
│   ├── 📁 images/
│   ├── 📁 icons/
│   ├── favicon.ico
│   └── grid-pattern.svg
├── 📁 styles/
├── .env.local                    # Variáveis de ambiente
├── .env.example                  # Exemplo de variáveis
├── tailwind.config.js
├── components.json               # Config Shadcn
├── next.config.js
├── package.json
├── tsconfig.json
└── README.md
```

---

## 🔧 Configuração de Variáveis de Ambiente

### **.env.local**
```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

# Admin Auth (opcional - para autenticação simples)
ADMIN_USERNAME=admin
ADMIN_PASSWORD=sua_senha_segura

# URLs
NEXT_PUBLIC_SITE_URL=https://seusite.com
NEXT_PUBLIC_ADMIN_URL=https://seusite.com/admin

# Integrações (opcional)
NEXT_PUBLIC_GOOGLE_ANALYTICS_ID=G-XXXXXXXXXX
NEXT_PUBLIC_FACEBOOK_PIXEL_ID=123456789
EMAILJS_SERVICE_ID=seu_service_id
EMAILJS_TEMPLATE_ID=seu_template_id
EMAILJS_PUBLIC_KEY=sua_public_key

# Upload de Imagens
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=seu_cloud_name
CLOUDINARY_API_KEY=123456789
CLOUDINARY_API_SECRET=sua_secret_key
```

---

## 🚀 Configuração de Deploy (Vercel)

### **vercel.json**
```json
{
  "framework": "nextjs",
  "buildCommand": "pnpm build",
  "devCommand": "pnpm dev",
  "installCommand": "pnpm install",
  "functions": {
    "app/api/**/*.ts": {
      "maxDuration": 30
    }
  },
  "headers": [
    {
      "source": "/admin/(.*)",
      "headers": [
        {
          "key": "X-Robots-Tag",
          "value": "noindex, nofollow"
        }
      ]
    }
  ],
  "redirects": [
    {
      "source": "/dashboard",
      "destination": "/admin",
      "permanent": true
    }
  ]
}
```

---

## 📦 Principais Dependências

### **package.json (principais deps)**
```json
{
  "dependencies": {
    "next": "^14.2.0",
    "react": "^18.3.0",
    "react-dom": "^18.3.0",
    "@supabase/supabase-js": "^2.45.0",
    "@radix-ui/react-accordion": "^1.2.0",
    "@radix-ui/react-dialog": "^1.1.0",
    "@radix-ui/react-dropdown-menu": "^2.1.0",
    "class-variance-authority": "^0.7.0",
    "clsx": "^2.1.0",
    "lucide-react": "^0.400.0",
    "tailwind-merge": "^2.4.0",
    "tailwindcss-animate": "^1.0.7",
    "zod": "^3.23.0",
    "react-hook-form": "^7.52.0",
    "@hookform/resolvers": "^3.7.0",
    "sonner": "^1.5.0",
    "framer-motion": "^11.3.0",
    "embla-carousel-react": "^8.1.0"
  },
  "devDependencies": {
    "@types/node": "^20.14.0",
    "@types/react": "^18.3.0",
    "@types/react-dom": "^18.3.0",
    "autoprefixer": "^10.4.19",
    "eslint": "^8.57.0",
    "eslint-config-next": "^14.2.0",
    "postcss": "^8.4.39",
    "tailwindcss": "^3.4.0",
    "typescript": "^5.5.0"
  }
}
```

---

## 🎯 Funcionalidades Implementadas

### **Site Público**
- ✅ Homepage responsiva com hero section
- ✅ Seção de cursos dinâmica (preços, descrições)
- ✅ Carrossel de depoimentos
- ✅ FAQ interativo (accordion)
- ✅ Formulário de contato com captura de leads
- ✅ SEO otimizado (meta tags, structured data)
- ✅ Performance otimizada (lazy loading, imagens otimizadas)

### **Painel Administrativo**
- ✅ Dashboard com estatísticas
- ✅ CRUD completo de cursos
- ✅ CRUD completo de depoimentos
- ✅ CRUD completo de FAQ
- ✅ Gestão de leads/contatos
- ✅ Upload de imagens
- ✅ Configurações gerais do site
- ✅ Interface responsiva e intuitiva

### **Recursos Técnicos**
- ✅ API Routes para operações CRUD
- ✅ Autenticação de admin
- ✅ Validação de dados (client + server)
- ✅ Error handling robusto
- ✅ Loading states
- ✅ Paginação para tabelas grandes
- ✅ Busca e filtros
- ✅ Backup automático via Supabase

---

## 🔐 Segurança

### **Medidas Implementadas**
- **RLS (Row Level Security)** no Supabase
- **Validação de entrada** com Zod
- **CSRF Protection** via Next.js
- **Rate Limiting** nas APIs
- **Sanitização** de inputs
- **Headers de segurança** via Vercel
- **Env variables** seguras
- **Admin routes** protegidas

---

## 📊 Performance & SEO

### **Otimizações**
- **Next.js App Router** (SSR/SSG)
- **Image Optimization** automática
- **Code Splitting** por rota
- **Lazy Loading** de componentes
- **CDN** via Vercel Edge
- **Meta tags** dinâmicas
- **Structured Data** (JSON-LD)
- **Sitemap** automático
- **Core Web Vitals** otimizado

---

## 🧪 Testing & Quality

### **Ferramentas Recomendadas**
```bash
# Testing
pnpm add -D jest @testing-library/react @testing-library/jest-dom
pnpm add -D playwright @playwright/test

# Code Quality
pnpm add -D eslint-config-prettier prettier
pnpm add -D husky lint-staged

# Type Checking
pnpm add -D @typescript-eslint/parser @typescript-eslint/eslint-plugin
```

---

## 📈 Monitoramento & Analytics

### **Integrações Sugeridas**
- **Vercel Analytics** (performance)
- **Google Analytics 4** (tráfego)
- **Facebook Pixel** (conversões)
- **Hotjar** (UX insights)
- **Sentry** (error tracking)

---

## 🚀 Comandos de Deploy

### **Setup Inicial**
```bash
# 1. Clone e setup
git clone <repo>
cd digital-sentinel
pnpm install

# 2. Setup Supabase
# - Criar projeto no Supabase
# - Executar SQL schema
# - Configurar Storage buckets
# - Copiar credenciais para .env.local

# 3. Setup Vercel
vercel login
vercel link
vercel env add NEXT_PUBLIC_SUPABASE_URL
vercel env add NEXT_PUBLIC_SUPABASE_ANON_KEY
vercel env add SUPABASE_SERVICE_ROLE_KEY

# 4. Deploy
vercel --prod
```

### **Comandos de Desenvolvimento**
```bash
# Desenvolvimento
pnpm dev

# Build local
pnpm build
pnpm start

# Linting & Type Check
pnpm lint
pnpm type-check

# Database
supabase db reset
supabase db push
```

---

## 📋 Checklist de Entrega

### **Desenvolvimento**
- [ ] Setup do ambiente de desenvolvimento
- [ ] Configuração do Supabase (schema + RLS)
- [ ] Implementação do site público
- [ ] Implementação do painel administrativo
- [ ] Testes básicos de funcionalidade
- [ ] Responsividade mobile/tablet/desktop

### **Deploy & Produção**
- [ ] Deploy na Vercel
- [ ] Configuração de domínio personalizado
- [ ] SSL configurado
- [ ] Analytics configurado
- [ ] SEO básico implementado
- [ ] Performance audit (Lighthouse)

### **Entrega para Cliente**
- [ ] Documentação de uso do painel admin
- [ ] Credenciais de acesso
- [ ] Backup inicial do banco de dados
- [ ] Manual de manutenção básica
- [ ] Contatos para suporte técnico

---

## 💰 Estimativa de Custos Mensais

### **Infraestrutura**
- **Vercel Pro:** $20/mês (opcional, gratuito para projetos pequenos)
- **Supabase Pro:** $25/mês (banco + storage + auth)
- **Domínio:** $10-15/ano
- **Total:** ~$45/mês + domínio

### **Integrações Opcionais**
- **Cloudinary:** $0-89/mês (dependendo do uso de imagens)
- **EmailJS:** $0-50/mês (formulários de contato)
- **Analytics:** Gratuito (Google Analytics)

---

## 📞 Suporte Técnico

### **Documentações Oficiais**
- [Next.js Docs](https://nextjs.org/docs)
- [Supabase Docs](https://supabase.com/docs)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [Vercel Docs](https://vercel.com/docs)

### **Comunidades**
- [Next.js GitHub](https://github.com/vercel/next.js)
- [Supabase Discord](https://discord.supabase.com)
- [Tailwind Discord](https://discord.gg/7NF8GNe)

---

*Documentação atualizada em: Julho 2025*
*Versão: 1.0*