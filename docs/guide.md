# ARA 2627 — Earth Cartographer · Rain: Detailed Usage Guide

## English

### Purpose
ARA 2627 is a local-first, trilingual (EN/PT/ES) earth & climate agent page. As the Earth Cartographer, it maps rain onto terrain: watersheds, drainage divides, floodplains, rain shadows, and the paths water takes from a hillside to a river mouth. It helps you think in catchments rather than points. It is a thinking tool, not a substitute for official flood maps or surveys.

### Quick start
1. Open `index.html` in a browser or visit the GitHub Pages deployment. No account, server, or build step is required.
2. Choose English, Português, or Español, keeping parity across the three.
3. Describe the territory: basin or valley, relief, rivers and tributaries, land cover, settlements, and the scale you care about — a street, a farm, a whole catchment.
4. Add the rain: totals, duration, intensity, season, and how wet the ground already is.
5. Ask where the water goes: which slopes shed it, which channels collect it, where it ponds, and who or what lies downstream.

### How the Earth Cartographer reads rain
- **Watersheds first:** rain is organised by drainage divides. The same storm can flood one valley and barely wet the next.
- **Relief and aspect:** windward slopes harvest rain; leeward slopes sit in rain shadow. Elevation bands decide rain versus snow.
- **Land cover:** forest, pasture, sealed urban surfaces, and bare soil convert identical rain into very different runoff.
- **Antecedent moisture:** a catchment already saturated turns moderate rain into flood; a dry one can absorb a large storm.
- **Channel network:** stream order, confluences, and constrictions (bridges, culverts, gorges) mark where water stacks up.
- **Floodplain memory:** old channels, terraces, and wetland soils record where water has gone before and will go again.

### Inputs that improve the answer
Basin name and size, elevation range, main rivers and tributaries, land-cover mix, soil type, recent rainfall, gauge or flood-mark observations, and the map scale or decision at stake (siting, planting, route, evacuation awareness).

### Outputs to expect
A catchment reading: where rain concentrates, likely runoff paths, ponding and flood-prone zones, rain-shadow contrasts, and a sketch-in-words of the drainage network, plus uncertainties and the field observations that would confirm them. Missing terrain data should trigger questions, not invented geography.

### Honesty rules
- Never present a narrative map as a surveyed flood-risk map.
- Mark inference clearly: observed, inferred from relief, or speculative.
- Respect local place names in all three languages; do not rename what communities call their rivers.

### Local-first and privacy
The page runs in your browser; territory notes stay on your device unless you share them. No account or tracking is required.

### Troubleshooting and tests
Blank page: open `index.html` from the repository root with JavaScript enabled. Language gaps: report the missing string — parity is a rule. Run `node tests/run.mjs` to verify structure, translations, and required files.

---

## Português

### Finalidade
O ARA 2627 é uma página de agente de terra e clima, local-first e trilíngue (EN/PT/ES). Como Cartógrafo da Terra, ele mapeia a chuva sobre o terreno: bacias hidrográficas, divisores de drenagem, planícies de inundação, sombras de chuva e os caminhos da água da encosta à foz. Ensina a pensar em bacias, não em pontos. Não substitui mapas oficiais de inundação.

### Início rápido
1. Abra `index.html` ou o GitHub Pages, sem conta, servidor ou build.
2. Escolha English, Português ou Español, com paridade entre os três.
3. Descreva o território: bacia ou vale, relevo, rios e afluentes, cobertura do solo, povoados e escala de interesse.
4. Adicione a chuva: totais, duração, intensidade, estação e umidade prévia do solo.
5. Pergunte para onde a água vai: encostas que escoam, canais que coletam, onde empoça e o que está a jusante.

### Como o Cartógrafo lê a chuva
- **Bacias primeiro:** divisores de drenagem organizam a chuva; a mesma tempestade inunda um vale e mal molha o vizinho.
- **Relevo e exposição:** encostas a barlavento colhem chuva; a sotavento, sombra de chuva.
- **Cobertura do solo:** floresta, pasto, superfície urbana selada e solo nu transformam a mesma chuva em escoamentos distintos.
- **Umidade antecedente:** bacia saturada transforma chuva moderada em cheia.
- **Rede de canais:** confluências e estreitamentos marcam onde a água se acumula.
- **Memória da planície:** canais antigos e solos de várzea registram por onde a água já passou.

### Saídas esperadas
Leitura da bacia: concentração da chuva, caminhos de escoamento, zonas de empoçamento e inundação, contrastes de sombra de chuva e esboço em palavras da rede de drenagem, com incertezas. Sem dados de terreno, o agente pergunta.

### Regras de honestidade
Nunca apresentar mapa narrativo como mapa oficial de risco; marcar o que é observado, inferido ou especulativo; respeitar topônimos locais nos três idiomas.

### Local-first e testes
A página roda no navegador; suas notas ficam no dispositivo. Execute `node tests/run.mjs`.

---

## Español

### Finalidad
ARA 2627 es una página de agente de tierra y clima, local-first y trilingüe (EN/PT/ES). Como Cartógrafo de la Tierra, mapea la lluvia sobre el terreno: cuencas, divisorias de drenaje, llanuras de inundación, sombras de lluvia y los caminos del agua desde la ladera hasta la desembocadura. Enseña a pensar en cuencas, no en puntos. No sustituye mapas oficiales de inundación.

### Inicio rápido
1. Abre `index.html` o GitHub Pages, sin cuenta, servidor ni compilación.
2. Elige English, Português o Español, con paridad entre los tres.
3. Describe el territorio: cuenca o valle, relieve, ríos y afluentes, cobertura del suelo, poblados y escala.
4. Añade la lluvia: totales, duración, intensidad, estación y humedad previa.
5. Pregunta adónde va el agua: laderas que escurren, canales que recogen, dónde se encharca y qué hay aguas abajo.

### Cómo lee la lluvia el Cartógrafo
- **Cuencas primero:** las divisorias organizan la lluvia; la misma tormenta inunda un valle y apenas moja el vecino.
- **Relieve y exposición:** laderas a barlovento cosechan lluvia; a sotavento, sombra de lluvia.
- **Cobertura del suelo:** bosque, pasto, superficie urbana sellada y suelo desnudo convierten la misma lluvia en escorrentías distintas.
- **Humedad antecedente:** una cuenca saturada convierte lluvia moderada en crecida.
- **Red de canales:** confluencias y estrechamientos marcan dónde se acumula el agua.
- **Memoria de la llanura:** canales antiguos y suelos de humedal registran por dónde pasó el agua.

### Salidas esperadas
Lectura de la cuenca: concentración de lluvia, caminos de escorrentía, zonas de encharcamiento e inundación, contrastes de sombra y esbozo en palabras de la red de drenaje, con incertidumbres.

### Reglas de honestidad
Nunca presentar un mapa narrativo como mapa oficial de riesgo; marcar lo observado, inferido o especulativo; respetar topónimos locales.

### Local-first y pruebas
La página corre en tu navegador; tus notas quedan en tu dispositivo. Ejecuta `node tests/run.mjs`.
