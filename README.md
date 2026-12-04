# CotaCurva

**Gerador de curvas de nível, perfis de elevação e terraplanagem** — ferramenta web em um único arquivo HTML. Gera curvas de nível a partir de dados de satélite/MDE ou de pontos levantados em campo, traça perfis de elevação e calcula movimentação de terra (corte e aterro), com exportação para **DXF, KML, PNG, PDF e XLSX**.

Criado por **Prof. Me. Rodrigo Gonçalves (Oswy)** · 📺 [youtube.com/@ProfOswy](https://www.youtube.com/@ProfOswy)

---

## Recursos

### Curvas de nível
- Geração por **área no mapa** (satélite/MDE) ou por **pontos de campo** (UTM + cota, via superfície TIN).
- **Busca de endereço/cidade** (com sugestões, restrita ao Brasil) e por coordenadas `lat, lon`.
- Seleção da área por **polígono** com vértices arrastáveis (fecha por duplo-clique, pelo 1º ponto ou arrastando um vértice até ele).
- Duas equidistâncias: **mestra** (rotulada) e **intermediária**.
- **Degradê de cores das altitudes** configurável (padrão Terreno verde→vermelho; também hipsométrico, azul, viridis, cinza e personalizado) e **tamanho da fonte** dos rótulos ajustável.

### Imagem de satélite
- Camadas **Satélite** (com nomes de municípios e limites) e **Mapa** (ruas).
- **Datas históricas** da imagem (Esri Wayback) para contornar nuvens.
- **Zoom além da resolução nativa**: a imagem é ampliada (pode ficar borrada) em vez de sumir, com aviso no limite de qualidade.
- **Exportar imagem do mapa** (independente das demais ferramentas), com **prévia e recorte**, **Norte** e **escala** no padrão cartográfico, em marca-d'água (cor e tamanho ajustáveis) e com as fontes creditadas.

### Perfil de elevação
- Traçado em **vários trechos** (polilinha): após 2 pontos, estende clicando na última bolinha.
- **Vértices arrastáveis** e **leitura interativa** ao passar o cursor sobre a linha (distância e cota).
- Comprimento, faixa de cotas, desnível e **declividade média**. Exporta **PNG** e **PDF**.

### Terraplanagem (corte e aterro)
- Critério da área: **cota de equilíbrio**, **cota fixa** ou **declividade** (plano inclinado que segue o caimento do terreno, com saldo ≈ 0).
- **Plataformas (sub-áreas) independentes**: vários patamares em cotas/critérios diferentes no mesmo terreno.
- **Rótulos de cota/declividade no mapa** e mapa de corte (vermelho) × aterro (azul).
- **Empolamento** e **fator de compactação** (volume de banco, solto para transporte, banco necessário e saldo — bota-fora/empréstimo).
- Esquemas explicativos nos termos técnicos (passar o mouse).
- Exporta **DXF** (UTM, abre no *Model*, pontos 3D por cota, plataformas e tabela de resultados), **PNG**, **PDF**, **Relatório PDF** e **Planilha XLSX** (com perfil médio terreno × projeto e todos os volumes).

### Exportações
- **DXF** em UTM/WGS84 (abre centralizado no *Model*, polilinhas 3D na cota, curvas mestras rotuladas).
- **KML** em coordenadas geográficas.
- **PNG** e **PDF** com polígono, legenda, barra de escala e créditos.

### Apoio e contato
- Botão **Pix** (copia e cola) para doações.
- **Contato** (sugestões, parcerias, críticas, elogios) com formulário que registra em uma planilha Google via Apps Script (ver `ContatoFerramentas_AppsScript.gs`).

## Como usar

1. Abra o `index.html` no navegador.
2. **Aba "Mapa / satélite":** busque o local, selecione a área (polígono) e clique em **Gerar curvas**.
3. **Aba "Pontos de campo":** cole os pontos no formato `E N Z` (um por linha), informe zona e hemisfério UTM e gere.
4. **Perfil de elevação:** clique em *Traçar perfil* e marque os pontos.
5. **Terraplanagem:** com o relevo gerado, escolha o critério (ou plataformas) e calcule.
6. Exporte no formato desejado.

## Hospedagem (GitHub Pages)

Mantenha o arquivo principal como **`index.html`** e ative o Pages em *Settings → Pages* (branch e pasta onde está o `index.html`). O endereço fica em `https://profoswy.github.io/CotaCurva/`.

## Fontes de dados e atribuição

- **Relevo (padrão):** AWS Terrain Tiles (Mapzen/Tilezen) — origem SRTM/3DEP — uso sob atribuição.
- **Elevação alternativa:** Open-Meteo (Copernicus ~90 m) e Open-Elevation (SRTM ~30 m).
- **Mapa e satélite:** Esri (World Imagery / World Street Map / Reference / Wayback).
- **Busca de endereços:** OpenStreetMap (Nominatim / Photon).
- **Bibliotecas:** Leaflet, D3, jsPDF e ExcelJS.

## Limitações

Os dados de elevação de satélite têm resolução aproximada de **~30–90 m** e destinam-se a **ensino, estudo regional e anteprojeto**. **Não substituem levantamento topográfico** (estação total, GNSS RTK ou aerofotogrametria) para projeto executivo. No modo de pontos de campo, a precisão é a do próprio levantamento.

## Licença

Todos os direitos reservados — veja [LICENSE.md](LICENSE.md). Uso pessoal e educacional é permitido; redistribuição, modificação e remoção de créditos exigem autorização do autor.

© 2026 Prof. Me. Rodrigo Gonçalves (Oswy)
