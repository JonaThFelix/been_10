# ⚡ Been e os Dez Portais

RPG de ação em 3ª pessoa, em mundo aberto, que roda no navegador em PC e celular. O jogo inteiro está em um único arquivo: `index.html`.

> Criado por **Jonathan**, em homenagem ao seu filho **Benjamin**.

---

## 📖 História

**A noite do B.** Há quatorze anos, um raio atravessou o telhado de uma cabana em Aldermoor. O bebê que ali dormia sobreviveu, com um **B** marcado na testa. Chamaram-no **Been**.

**O pacto quebrado.** Cinco casas guardavam os reinos: Zéfiro (raio), Ignis (fogo), Umbra (sombras), Silvae (natureza) e Aqualis (água). Em uma noite de lua, alguém acordou o **Golem Primordial**, e as casas passaram a lutar entre si.

**Os dez portais.** Só quem carrega o raio pode cruzá-los. Um velho sábio dá conselhos, e o Mago Negro esconde sua loja em cada reino.

**A libertação.** Com o golem destruído, Been atravessa o portal dourado até a sala do trono. O povo aplaude, há confetes e música, e os créditos sobem como num filme.

### Personagens
- **Been:** herói de 14 anos, cabelo loiro cacheado, roupa preta sem capa e a letra B na testa e no peito. É da Casa Zéfiro.
- **Lorenzzo:** mago aliado, de cabelo preto liso e a marca "zz".
- **Sábio:** dá uma dica para cada fase.
- **Mago Negro:** ancião alado, dono da Loja Perdida.

---

## 🎮 Como jogar

Em cada fase, derrote **30 inimigos**, que surgem aos poucos de portais místicos. Depois vença o chefe e atravesse o portal.

### PC
| Ação | Comando |
|---|---|
| Mover | W A S D ou setas |
| Correr | Shift |
| Pular | Espaço |
| Abaixar | C |
| Atacar na direção do mouse | Clique |
| Atacar o inimigo mais próximo | F |
| Ataque carregado | Segurar o clique ou F |
| Especial | Q |
| Interagir | Clicar no personagem próximo, ou E |

### Celular (tela na horizontal)
- **Esquerda:** joystick.
- **Direita:** botões de ataque (varinha e raio) e de movimento (correr, abaixar e pular).
- **Cenário:** tocar ataca naquela direção, e segurar carrega o golpe.
- **Personagens:** chegue perto e toque neles.
- **Tela cheia:** botão ⛶. No iPhone, se não funcionar, use Compartilhar > Adicionar à Tela de Início.

### Vida e energia
- **Vida (vermelha):** volta cheia a cada fase.
- **Energia (azul):** é gasta nos ataques. Começa a fase pela metade e recarrega 9 pontos por segundo, após 1,2 s sem gastar.
- **Especial:** com a energia em 100%, a barra fica amarela. O especial gasta tudo, elimina os inimigos comuns e tira 20% da vida máxima do chefe (12% do golem).
- **Ataque carregado:** causa 3,5 vezes o dano e gasta 28 pontos a mais.

---

## 🗺️ Fases

| Fase | Mapa | Cenário | Inimigos | Chefe |
|---|---|---|---|---|
| 1 | Pátio de Aldermoor | Ruínas | Bruxos | Prefeito Umbra |
| 2 | Biblioteca Submersa | Alagado | Bruxos | Arquivista Aqualis |
| 3 | Floresta Sombrafria | Floresta | Lobisomens | Alfa Prateado |
| 4 | Cemitério de Vel | Sombrio, com relâmpagos | Zumbis | Coveiro Rei |
| 5 | Reino de Pyrion | Deserto | Bruxos | Rainha Ignis |
| 6 | Torres de Aeris | Deserto, com relâmpagos | Bestas aladas | Grifo Ancestral |
| 7 | Criptas de Noctis | Sombrio, com relâmpagos | Zumbis | Lich de Noctis |
| 8 | Santuário Celestial | Ruínas | Celestiais | Serafim Caído |
| 9 | Abismo das Bestas | Floresta | Monstros | Devorador |
| 10 | Coração do Golem | Sombrio, com relâmpagos | Monstros | Golem Primordial |

## ⚔️ Combate
- **Inimigos:** ficam mais fortes a cada fase. Usam golpes, esferas negras com raios, leques de magia (a partir da fase 3), raios no chão (a partir da fase 2) e investidas em alta velocidade.
- **Chefes:** alternam feitiços baixos (pule) e altos (abaixe-se), em grupos de 3 até a fase 6 e de 5 depois. Cada um tem animação de morte.
- **Golem:** a cada 6 s, lança feitiços no chão que criam novos inimigos, até ser destruído.
- **Relâmpagos:** ferem quem estiver muito perto.

**Dificuldades:** Fácil (0,6×), Normal (1×), Difícil (1,5×) e Mago (2,2×), aplicadas à vida e ao dano dos inimigos.

---

## 🪄 Loja Perdida

A loja tem inventário e desenhos dos itens. A moeda é o **florin**, deixado pelos inimigos, que às vezes deixam uma poção (+25 de vida).

| Item | Dano | Energia | Preço |
|---|---|---|---|
| Varinha Elenwë | 20 | 7,5 | Inicial |
| Varinha Ithilmar | 32 | 9 | 60 |
| Arco Élfico Elanor | 50 | 7,5 | 160 |
| Machado Durinhal (corpo a corpo) | 55 | 4,5 | 120 |
| Espada Anárion (corpo a corpo) | 62 | 4,5 | 220 |
| Cajado Místico Aerendil | 85 | 18 | 350 |
| Poção de vida (restaura tudo) | - | - | 30 |
| Mago Lorenzzo (20 segundos) | 40 por raio | - | 90 |

O Lorenzzo luta sozinho ao lado de Been e não recebe dano. Quando o tempo acaba, é preciso comprá-lo de novo.

---

## 🛠️ Especificações técnicas
- **Base:** HTML, CSS e JavaScript em um arquivo, com Three.js r128 carregado pelo cdnjs.
- **Personagens:** modelados por código, com articulações e animações.
- **Visual:** texturas geradas por código, sombras, névoa, partículas, raios e reflexo nas poças (só no PC).
- **Áudio:** música e efeitos gerados pela Web Audio API.
- **Desempenho:** no celular há menos inimigos simultâneos (4, contra 6 no PC), sombras menores e menos partículas. A resolução cai se o jogo ficar lento.

## 🚀 Publicação
1. Envie o `index.html` para Netlify, Vercel ou GitHub Pages.
2. Abra o link no PC e no celular. É preciso internet para carregar o Three.js.

## ⚠️ Limitações e testes
- O progresso não é salvo: recarregar a página reinicia o jogo.
- Os personagens não têm o acabamento de um jogo comercial. Para isso, seriam necessários modelos 3D animados (`.glb`).
- Os testes foram feitos em navegador simulado e em partes do jogo. Falta jogar as dez fases completas e testar em celulares reais.
