# MyDashboards — Projeto 3
**ISTEC · Design de Interação / Multimédia**
*Computação Orientada a Dados e Sistemas Interativos Web*

---

## 🔗 Acesso Online

> **[Ver no GitHub Pages →](https://SEU-USERNAME.github.io/MyDashboards)**

---

## 📁 Estrutura do Repositório

```
MyDashboards/
├── index.html              ← Landing page (portal de entrada)
├── README.md
├── dashboard1/
│   └── index.html          ← Dashboard 1: Pulso do Planeta
└── dashboard2/
    └── index.html          ← Dashboard 2: Laboratório Visual
```

---

## 📊 Dashboard 1 — Pulso do Planeta (Painel Informativo)

### Descrição
Visualização generativa contínua e não-interativa que traduz dados atmosféricos e de rastreamento orbital em composições visuais dinâmicas.

### APIs Utilizadas

#### 1. Open-Meteo API
- **URL base:** `https://api.open-meteo.com/v1/forecast`
- **Tipo:** Pública, sem autenticação (sem API key)
- **Endpoint utilizado:**
  ```
  https://api.open-meteo.com/v1/forecast
    ?latitude=41.1579
    &longitude=-8.6291
    &current=temperature_2m,relative_humidity_2m,wind_speed_10m,weathercode
    &timezone=Europe/Lisbon
  ```
- **Dados recebidos:**
  - `temperature_2m` — Temperatura do ar a 2 metros (°C)
  - `wind_speed_10m` — Velocidade do vento a 10 metros (km/h)
  - `relative_humidity_2m` — Humidade relativa (%)
  - `weathercode` — Código WMO do estado do tempo (0=limpo, 61=chuva, 95=trovoada, etc.)
- **Frequência de atualização:** A cada 30 segundos

#### 2. Where The ISS At API (Open-Notify)
- **URL base:** `https://api.wheretheiss.at/v1/satellites/25544`
- **Tipo:** Pública, sem autenticação
- **Dados recebidos:**
  - `latitude` / `longitude` — Posição geográfica atual da ISS
  - `altitude` — Altitude orbital em km
  - `velocity` — Velocidade orbital em km/h
- **Frequência de atualização:** A cada 5 segundos (a ISS move-se ~7.7 km/s)

### Mapeamento Visual (p5.js)

| Dado | Variável Visual |
|------|----------------|
| `temperature_2m` | Raio e cor do pulso central (azul=frio → vermelho=quente) |
| `weathercode` | Matiz base das partículas e do sistema de cores |
| `wind_speed_10m` | Velocidade horizontal das partículas; largura da barra de vento |
| `relative_humidity_2m` | Arco de progresso (canto inferior direito) |
| `latitude/longitude ISS` | Posição do marcador ISS no mapa plano |
| Movimento da ISS | Spawn de anéis de propagação orbital |

---

## 🎨 Dashboard 2 — Laboratório Visual (Painel de Edição)

### Descrição
Painel interativo de pós-processamento de imagem. O utilizador pesquisa e carrega fotografias profissionais via API e aplica filtros pixel-a-pixel em tempo real.

### API Utilizada

#### Unsplash API
- **URL base:** `https://api.unsplash.com`
- **Tipo:** Pública com autenticação gratuita (Access Key)
- **Registo:** [unsplash.com/developers](https://unsplash.com/developers) — conta gratuita, 50 req/hora
- **Endpoint utilizado:**
  ```
  GET https://api.unsplash.com/photos/random
    ?query={termo_de_pesquisa}
    &orientation=landscape
    &client_id={ACCESS_KEY}
  ```
- **Dados recebidos:**
  - `urls.regular` — URL da imagem (~1080px largura)
  - `user.name` / `user.links.html` — Créditos do fotógrafo
  - `description` — Descrição da imagem

### Técnicas de Pós-Processamento (p5.js `pixels[]`)

| Filtro | Algoritmo |
|--------|-----------|
| **Grayscale** | Luma: `0.299R + 0.587G + 0.114B` |
| **Invert** | `255 - valor` por canal |
| **Thermal** | Mapeamento de paleta de calor (preto→azul→ciano→verde→amarelo→vermelho) |
| **Glitch** | Offset horizontal de linhas com função sinusoidal + seed aleatória |
| **Pixelate** | Média de blocos N×N, reescrita uniforme |
| **Edge Detection** | Operador Sobel 3×3 (Gx, Gy → magnitude) |
| **Noise** | Perturbação gaussiana por canal |
| **Dissolve** | Mistura estocástica pixel-a-pixel com imagem original |

### Controlos Interativos

- **Sliders:** Intensidade do filtro, brilho, dissolve, scan lines
- **Rato (drag):** Geração de splashes de glitch local na posição do cursor
- **Scroll:** Zoom na imagem (0.3× a 3.0×)
- **Tecla R:** Reset de todos os parâmetros
- **Tecla S:** Guardar o canvas como PNG

---

## ⚙️ Tecnologias

- **[p5.js](https://p5js.org/)** v1.9.3 — Canvas, desenho e manipulação de píxeis
- **Fetch API** — Comunicação assíncrona com as APIs externas
- **GitHub Pages** — Hospedagem pública gratuita

---

## 🚀 Como Publicar no GitHub Pages

1. Criar repositório público `MyDashboards` no GitHub
2. Fazer upload de todos os ficheiros mantendo a estrutura de pastas
3. Em *Settings → Pages*, selecionar branch `main`, pasta `/ (root)`
4. Aguardar 1–2 minutos e aceder ao URL gerado

---

## ⚠️ Nota sobre API Keys

O Dashboard 2 requer uma **Unsplash Access Key** gratuita. A chave é inserida pelo utilizador no próprio painel (campo na sidebar) e **não é armazenada no código**, garantindo que não é exposta no repositório público.

Para obter a chave:
1. Criar conta em [unsplash.com/developers](https://unsplash.com/developers)
2. Criar uma nova aplicação
3. Copiar a **Access Key** (não a Secret Key)

---

*Projeto desenvolvido para ISTEC · Projeto 3 · p5.js Dashboards*
