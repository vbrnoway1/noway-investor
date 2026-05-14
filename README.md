Site institucional + ferramentas interativas para a captação Seed de **R$ 4,8M @ R$ 60M pre-money**.

| Página | Função |
|---|---|
| [01-hero.html](01-hero.html) | Tese + Tração + Round + Time (entrada) |
| [02-dashboard.html](02-dashboard.html) | 4 Estratégias + Decision Center + Sensitivity |
| [03-engine.html](03-engine.html) | Growth Engine interativo (12 sliders ao vivo) |
| [04-chatbot.html](04-chatbot.html) | Victor · agente que responde investidores |

---

## Publicar no GitHub Pages (grátis · 5 minutos)

GitHub Pages serve o site estático direto do repositório. Funciona 100% — gráficos, sliders, chatbot com keyword matcher. **Limitação:** o chatbot via Claude API real (LLM) requer Vercel (ver `DEPLOY.md`); no GitHub Pages, o Victor usa o matcher local com 30+ entradas curadas + fallback honesto.

### Passo a passo

**1. Criar repositório no GitHub**

- Acesse https://github.com/new
- Repository name: `noway-investor` (ou o que preferir)
- Privacy: **Public** (GitHub Pages grátis só funciona em repos públicos com plano free; se for Pro/Team, pode ser private)
- ✗ NÃO marque "Add README" / "gitignore" — o repo já tem
- Create repository

**2. Subir os arquivos**

No terminal, dentro da pasta `noway-mockups`:

```bash
cd /Users/victorbueno/Desktop/noway-mockups

git init
git add .
git commit -m "Noway investor site v1"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/noway-investor.git
git push -u origin main
```

Substitua `SEU_USUARIO` pelo seu username GitHub.

**3. Ativar GitHub Pages**

- No repositório → **Settings** → **Pages** (menu lateral)
- Source: **Deploy from a branch**
- Branch: **main** · Folder: **/ (root)**
- Save

Aguarde 1–2 minutos. Vai aparecer um aviso verde:

> ✓ Your site is live at `https://SEU_USUARIO.github.io/noway-investor/`

Essa é a URL pública pra mandar pros investidores.

**4. Testar**

Acesse a URL. Deve abrir direto na hero (`index.html` redireciona pra `01-hero.html`). Teste:
- Nav superior funcionando entre as 4 páginas
- Growth Engine: arrastar sliders, mexer cenários, ver gráficos atualizarem
- Chatbot (aba 04): perguntar "qual a folha salarial?" — Victor responde

### Domínio custom (opcional)

Settings → Pages → Custom domain → `investidores.noway.com.br` (ou similar). No DNS da Noway, criar CNAME apontando pra `SEU_USUARIO.github.io`.

---

## Atualizar o site depois

```bash
cd /Users/victorbueno/Desktop/noway-mockups
git add .
git commit -m "atualização DRE mês X"
git push
```

GitHub Pages reconstrói automaticamente em ~30 segundos.

---

## Quando faz sentido migrar pra Vercel

GitHub Pages atende **95% do caso**. Migrar pra Vercel só quando:

- Quer o Victor com **Claude API real** (responde QUALQUER pergunta, não só keywords pré-mapeados). Custo: ~US$ 1,50–10 pra 100 investidores.
- Precisa de **analytics avançado** ou rotas dinâmicas.

Setup Vercel em **`DEPLOY.md`** (mesma pasta) — 3 comandos.

---

## Estrutura do projeto

```
noway-mockups/
├── index.html                  Redirect pra 01-hero.html
├── 01-hero.html                Tese + Tração + Round + Time
├── 02-dashboard.html           4 Estratégias + Decision Center
├── 03-engine.html              Growth Engine (12 sliders ao vivo)
├── 04-chatbot.html             Victor (keyword matcher + fallback API)
├── api/chat.js                 (só Vercel) Claude API serverless
├── data/knowledge.txt          (só Vercel) 132K chars dos 4 docs oficiais
├── build-knowledge.py          (só Vercel) regenera knowledge.txt
├── vercel.json                 Config Vercel
├── package.json
├── DEPLOY.md                   Setup Vercel + Claude API
└── README.md                   Este arquivo (setup GitHub)
```

---

**Round em aberto. 8 cotas. R$ 600K cada · 1% da Noway.** victor@noway.com.br

