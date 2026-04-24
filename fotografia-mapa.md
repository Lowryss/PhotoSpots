# Comunidade de Fotografia - Web App (Plano de Desenvolvimento)

## 1. Objetivo
Criar um Web App focado em uma comunidade de fotografia. O app exibirá um mapa interativo com os melhores pontos (spots) para tirar fotos, incluindo as paletas de cores dominantes desses locais.

## 2. Stack Tecnológico
- **Frontend**: HTML5, CSS3 Vanilla (com variáveis CSS e design moderno).
- **Mapa**: Leaflet.js usando mapas gratuitos (ex: CartoDB Positron para um visual mais clean/dark).
- **Animações**: GSAP (para transições suaves na UI e no mapa).
- **Dados**: Inicialmente mockados localmente no JS (coordenadas, fotos, paleta de cores).

## 3. Arquitetura da Interface (UI)
A interface será dividida em duas áreas principais para uma sensação de "Aplicativo":
- **Sidebar (Lateral)**: Uma lista rolável de "Spots" de fotografia. Cada item na lista (card) mostrará a foto do local, o nome e uma mini-paleta de cores.
- **Área Principal (Mapa)**: O mapa do Leaflet ocupando o restante da tela, com marcadores customizados para os spots.

## 4. Passos de Implementação
- [x] Fase 1: Criar plano de desenvolvimento (`fotografia-mapa.md`).
- [ ] Fase 2: Estruturar o `index.html` com os CDNs do GSAP e Leaflet.
- [ ] Fase 3: Criar o layout responsivo base (CSS).
- [ ] Fase 4: Implementar o mapa Leaflet com dados mockados.
- [ ] Fase 5: Aplicar animações do GSAP na inicialização e interações.

## 5. Design Aesthetics (Regras de Ouro)
- Paleta moderna e escura/neutra para dar destaque às fotografias.
- Tipografia limpa (Inter ou DM Sans).
- Efeitos Glassmorphism e sombras suaves.
- Marcadores de mapa personalizados.
