# Palette Generator - Backend API

API REST desenvolvida em FastAPI para geração de paletas de cores estilo Tailwind CSS.

## 🏗️ Arquitetura

![Arquitetura da Aplicação](architecture.svg)

A API se comunica com o frontend via HTTP/REST, persiste dados no SQLite e integra com APIs externas (The Color API e Unsplash API).

## 🚀 Funcionalidades

- Geração automática de tons 50-900 usando algoritmo HLS
- Geração de harmonias de cores (análoga, complementar, tríade, tetrádica)
- Extração de paletas de cores de imagens
- CRUD completo de paletas
- Organização por projetos
- Integração com The Color API
- Integração opcional com Unsplash API

## 🛠️ Tecnologias

- **FastAPI** 0.104.1 - Framework web moderno e rápido
- **SQLAlchemy** 2.0.23 - ORM para Python
- **SQLite** - Banco de dados relacional leve
- **Pydantic** 2.5.0 - Validação de dados e schemas
- **httpx** 0.25.1 - Cliente HTTP assíncrono
- **Pillow** 10.1.0 - Processamento de imagens
- **ColorThief** 0.2.1 - Extração de cores dominantes
- **Uvicorn** 0.24.0 - Servidor ASGI
- **Python** 3.11+

## ⚙️ Instalação Local

```bash
# Navegar para o diretório do backend
cd backend

# Criar ambiente virtual (recomendado)
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Instalar dependências
pip install -r requirements.txt

# Executar servidor de desenvolvimento
uvicorn app.main:app --reload
```

O servidor estará disponível em: **http://localhost:8000**

Documentação interativa: **http://localhost:8000/docs**

Documentação ReDoc: **http://localhost:8000/redoc**

## 🐳 Docker

```bash
# Build da imagem
docker build -t palette-backend .

# Executar container
docker run -p 8000:8000 palette-backend
```

## 🌐 API Externa

### The Color API (Principal)
- **URL**: https://www.thecolorapi.com
- **Uso**: Geração de harmonias de cores
- **Autenticação**: Não requerida
- **Rotas utilizadas**:
  - `GET /scheme` - Gera esquemas de cores baseados em harmonia
  - `GET /id` - Informações detalhadas sobre uma cor

#### Exemplo de Uso:
```python
# app/services/color_api_service.py
from app.services.color_api_service import get_color_harmonies

colors = await get_color_harmonies("#3b82f6", "analogic", count=5)
# Retorna: ["#3b82f6", "#3bf6d7", "#82f63b", "#f6d73b", "#f63b82"]
```

### Unsplash API (Opcional)
- **URL**: https://api.unsplash.com
- **Uso**: Buscar imagens para extração de cores
- **Autenticação**: Access Key necessária (gratuita)
- **Configuração**: Editar `UNSPLASH_ACCESS_KEY` em `app/routes/external.py`
- **Rate Limit**: 50 requisições/hora (plano gratuito)
- **Status**: Configurável (não é obrigatória)

Para configurar:
1. Obtenha uma Access Key em https://unsplash.com/oauth/applications
2. Substitua `YOUR_UNSPLASH_ACCESS_KEY` em `app/routes/external.py`

## 📚 Endpoints Principais

### Paletas

- `POST /api/palettes` - Criar paleta
- `GET /api/palettes` - Listar paletas (paginado, com filtros)
- `GET /api/palettes/{id}` - Detalhar paleta
- `PUT /api/palettes/{id}` - Atualizar paleta
- `DELETE /api/palettes/{id}` - Deletar paleta

### Geração de Cores

- `POST /api/palettes/generate` - Gerar tons de uma cor base
- `POST /api/palettes/harmonies` - Gerar harmonias (The Color API)
- `POST /api/palettes/from-image` - Extrair cores de imagem

### Projetos

- `POST /api/projects` - Criar projeto
- `GET /api/projects` - Listar projetos
- `GET /api/projects/{id}/palettes` - Paletas de um projeto
- `DELETE /api/projects/{id}` - Deletar projeto

### API Externa

- `GET /api/external/color-info?hex={hex}` - Info sobre cor (The Color API)
- `GET /api/external/unsplash?query={query}` - Buscar imagens (Unsplash)

### Health Check

- `GET /health` - Status da API

## 📂 Estrutura de Pastas

```
backend/
├── app/
│   ├── models/
│   │   ├── __init__.py
│   │   └── palette.py          # Models SQLAlchemy: Palette, Project
│   ├── routes/
│   │   ├── __init__.py
│   │   ├── palettes.py         # Endpoints de paletas e geração
│   │   └── external.py         # Integração com APIs externas
│   ├── schemas/
│   │   ├── __init__.py
│   │   └── palette.py          # Schemas Pydantic (validação)
│   ├── services/
│   │   ├── __init__.py
│   │   ├── color_generator.py  # Algoritmo HLS para gerar tons
│   │   ├── color_api_service.py # Cliente The Color API
│   │   └── image_extractor.py  # Extração de cores (ColorThief)
│   ├── utils/
│   │   ├── __init__.py
│   │   └── color_helpers.py    # Funções auxiliares de validação
│   ├── __init__.py
│   ├── database.py             # Setup SQLAlchemy e conexão
│   └── main.py                 # App FastAPI e configuração
├── Dockerfile
├── requirements.txt
├── .dockerignore
├── .gitignore
└── README.md
```

## 🔬 Algoritmo de Geração

O sistema usa o espaço de cores **HLS** (Hue, Lightness, Saturation):

```python
# 1. HEX → RGB
r, g, b = hex_to_rgb("#3b82f6")

# 2. RGB → HLS
h, l, s = rgb_to_hls(r/255, g/255, b/255)

# 3. Variar apenas Lightness (L)
# Manter Hue (H) e Saturation (S) constantes

# 4. HLS → RGB → HEX
```

**Por que HLS?**
- Mantém a matiz (hue) constante → mesma cor
- Varia apenas luminosidade → tons claros/escuros harmoniosos
- Mantém saturação → intensidade consistente

## 🗄️ Banco de Dados

### SQLite com 2 tabelas:

**`palettes`**
- `id` (INTEGER PRIMARY KEY)
- `name` (VARCHAR)
- `description` (VARCHAR)
- `base_color` (VARCHAR) - Cor base em hex
- `shades` (JSON) - Tons 50-900
- `project_id` (INTEGER, FOREIGN KEY)
- `tags` (VARCHAR) - Tags separadas por vírgula
- `created_at` (TIMESTAMP)

**`projects`**
- `id` (INTEGER PRIMARY KEY)
- `name` (VARCHAR)
- `description` (VARCHAR)
- `created_at` (TIMESTAMP)

### Relacionamentos:
- 1 Project → N Palettes (um projeto pode ter várias paletas)
- 1 Palette → 0 ou 1 Project (uma paleta pode pertencer a um projeto)
- Deleção em cascata: remover projeto remove suas paletas

O banco é criado automaticamente na primeira execução em `palettes.db`.

## 📝 Exemplos de Uso

### Criar paleta:
```bash
curl -X POST http://localhost:8000/api/palettes \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Ocean Blue",
    "base_color": "#3b82f6",
    "tags": "azul, corporativo"
  }'
```

### Gerar tons:
```bash
curl -X POST http://localhost:8000/api/palettes/generate \
  -H "Content-Type: application/json" \
  -d '{"base_color": "#3b82f6"}'
```

### Gerar harmonias:
```bash
curl -X POST http://localhost:8000/api/palettes/harmonies \
  -H "Content-Type: application/json" \
  -d '{
    "base_color": "#3b82f6",
    "mode": "triad"
  }'
```

### Listar paletas:
```bash
curl "http://localhost:8000/api/palettes?page=1&limit=10&tag=azul"
```

## 🔗 Repositório do Frontend

**Frontend (React)**: https://github.com/viniguislande/palette-generator-frontend

Este backend faz parte do projeto completo Palette Generator. O frontend React se comunica com esta API via REST.

## 📄 Licença

Projeto Acadêmico - Livre para uso educacional

## 👨‍💻 Autor

Desenvolvido como projeto acadêmico MVP - 2024
