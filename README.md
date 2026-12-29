# ⚡ Been e os Dez Portais

RPG de ação em 3ª pessoa que roda no navegador, para PC e celular. O jogo inteiro está em um único arquivo: `lorenzzo.html`.

---

## 📖 A história

### A noite do B
Há quatorze anos, um raio atravessou o telhado de uma cabana em Aldermoor. O bebê que ali dormia sobreviveu, com um **B** marcado na testa. Chamaram-no **Been**.

### O pacto quebrado
Cinco casas guardavam os reinos e mantinham um pacto de paz:

| Casa | Poder |
|---|---|
| Zéfiro (a de Been) | Raio |
| Ignis | Fogo |
| Umbra | Sombras |
| Silvae | Natureza |
| Aqualis | Água |

Em uma noite de lua, alguém acordou o **Golem Primordial**. O pacto se rompeu e as casas passaram a lutar entre si. Se o golem não cair, Aldermoor vira pedra.

### A jornada
Só quem carrega o raio pode cruzar os dez portais.

1. No **Pátio de Aldermoor**, os antigos colegas viram rivais, liderados pelo Prefeito Umbra.
2. Na **Biblioteca Submersa**, o Arquivista Aqualis guarda os segredos afogados do pacto.
3. A **Floresta Sombrafria** pertence aos lobisomens do Alfa Prateado.
4. No **Cemitério de Vel**, o Coveiro Rei levanta os mortos.
5. No **Reino de Pyrion**, a Rainha Ignis defende seu trono de fogo.
6. Nas **Torres de Aeris**, o Grifo Ancestral comanda as bestas aladas.
7. Nas **Criptas de Noctis**, o Lich espera na escuridão.
8. No **Santuário Celestial**, o Serafim Caído já não protege ninguém.
9. No **Abismo das Bestas**, o Devorador consome o que resta dos reinos.
10. No **Coração do Golem**, Been enfrenta o Golem Primordial.

Quando o golem vira poeira, o B de Been brilha sobre as cinco casas e Aldermoor está livre.

### Personagens
- **Been:** bruxo de 14 anos, cabelo loiro e cacheado, roupa preta sem capa e a letra B na testa e no peito.
- **Lorenzzo:** mago aliado, vendido na Loja Perdida por 90 florins. Luta ao lado de Been por 20 segundos.
- **Sábio de dourado:** dá uma dica para passar cada fase.
- **Mago Negro:** ancião alado e oculto, dono da Loja Perdida de cada mapa.

---

## 🎮 Como jogar

**Objetivo:** derrotar todos os inimigos da fase, vencer o chefe que surge depois e atravessar o portal.

### Controles no PC
| Ação | Tecla |
|---|---|
| Mover | W A S D ou setas |
| Correr | Shift |
| Pular | Espaço |
| Abaixar | C |
| Atacar na direção do mouse | Clique (pode segurar) |
| Atacar o inimigo mais próximo | F |
| Especial | Q |
| Falar ou abrir a loja | E |

### Controles no celular
Joga-se apenas com a tela na horizontal. O joystick fica à esquerda e, à direita, ficam os botões Magia, Pular, Abaixar, Correr (liga e desliga), Especial e Falar. A mira vai no inimigo mais próximo.

### Barras e minimapa
- **Vermelha:** vida. **Azul:** energia, que se recupera sozinha. **Amarela:** especial.
- O especial enche ao causar dano e derrotar inimigos. Ele elimina os inimigos comuns e tira 25% da vida máxima do chefe.
- No minimapa, Been é branco, inimigos são vermelhos, o sábio é amarelo, o Mago Negro é roxo e o portal é ciano.

### Desviando do chefe
O chefe alterna dois ataques: **pule** os feitiços baixos e **abaixe-se** nos altos. Ele lança 1 projétil por vez nas fases 1 e 2, 3 nas fases 3 a 6 e 5 da fase 7 em diante.

---

## 🗺️ Fases

| Fase | Mapa | Inimigos | Chefe |
|---|---|---|---|
| 1 | Pátio de Aldermoor | Bruxos | Prefeito Umbra |
| 2 | Biblioteca Submersa | Bruxos | Arquivista Aqualis |
| 3 | Floresta Sombrafria | Lobisomens | Alfa Prateado |
| 4 | Cemitério de Vel | Zumbis | Coveiro Rei |
| 5 | Reino de Pyrion | Bruxos | Rainha Ignis |
| 6 | Torres de Aeris | Bestas aladas | Grifo Ancestral |
| 7 | Criptas de Noctis | Zumbis | Lich de Noctis |
| 8 | Santuário Celestial | Seres celestiais | Serafim Caído |
| 9 | Abismo das Bestas | Monstros | Devorador |
| 10 | Coração do Golem | Monstros | Golem Primordial |

A fase 1 tem 4 inimigos comuns, e cada fase seguinte ganha mais um. A vida e a força dos inimigos também crescem.

**Dificuldades:** Fácil (0,6×), Normal (1×), Difícil (1,5×) e Mago (2,2×). O multiplicador vale para a vida e o dano dos inimigos.

---

## 🪄 Loja Perdida

A moeda é o **florin**. Cada inimigo derrotado deixa cair florins ou, com 30% de chance, vida (+25).

| Item | Tipo | Dano | Preço |
|---|---|---|---|
| Varinha Elenwë | Distância | 20 | Inicial |
| Varinha Ithilmar | Distância | 32 | 60 |
| Varinha Galadrith | Distância | 46 | 160 |
| Machado Durinhal | Corpo a corpo | 55 | 120 |
| Espada Anárion | Corpo a corpo | 62 | 220 |
| Cajado Místico Aerendil | Distância | 85 | 350 |
| Poção | Restaura toda a vida | - | 30 |

---

## 🛠️ Especificações técnicas

- **Base:** HTML, CSS e JavaScript em um único arquivo.
- **3D:** Three.js r128, carregado pelo CDN cdnjs.
- **Personagens:** modelados por código, com articulações e animações de andar, correr, pular, abaixar, atacar e cair.
- **Texturas:** geradas por código (tecido, couro, pelo, pele, rocha e pedra), com mapas de normais e de rugosidade.
- **Visual:** céu noturno com lua, sombras suaves, reflexo planar nas poças, feixes de luz, poeira, partículas, cristais, rastro nos golpes corpo a corpo e correção de cor.
- **Áudio:** música e efeitos gerados pela Web Audio API, sem arquivos externos.
- **Responsividade:** a tela se ajusta ao tamanho da janela, com aviso para virar o celular.

---

## 🚀 Como publicar

1. Renomeie `lorenzzo.html` para `index.html`.
2. Envie para um serviço de hospedagem estática, como Netlify, Vercel ou GitHub Pages.
3. Abra o link no PC e no celular para testar.

É preciso ter internet para carregar o Three.js. O som começa depois do primeiro clique.

---

## 📌 Histórico de desenvolvimento

- **Versão 1:** história, 10 fases, chefes, loja, controles para PC e celular, música e efeitos.
- **Versão 2:** personagens articulados no lugar dos blocos, novas texturas, telas de história, reflexo nas poças, rastro nos golpes e câmera mais próxima.

## ⚠️ Limitações conhecidas

- O código passou por checagem de sintaxe, mas ainda não foi testado em navegador pelo assistente.
- O progresso não é salvo: ao recarregar a página, o jogo recomeça.
- Os personagens não têm o acabamento de um MMORPG comercial.
- O céu é uma simulação de HDRI, e não há oclusão de ambiente nem desfoque de movimento completos.

## 💡 Próximos passos possíveis

- Modelos 3D animados em `.glb`.
- Salvamento do progresso.
- Ajuste de dificuldade e desempenho após os testes.
