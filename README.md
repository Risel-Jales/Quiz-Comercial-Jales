
# Quiz Comercial — Liga Semanal

Treinamento gamificado de abordagem, prospecção, objeções e negociação, com base em princípios de **Persuasão (Cialdini)** e **Leis do Poder (Greene)**. Inclui:

- Banco com 56 questões (5 alternativas), adaptado ao contexto B2B de combustíveis (ANP, SLA, roteirização, qualidade por lote etc.).
- Não repetição entre jogadas (LocalStorage) e embaralhamento das alternativas.
- Login simples por nome, **Liga Semanal** e ranking local (sem backend).
- Relatório por trilha e por princípio com recomendações.

## Como executar

1. Baixe/extraia a pasta `quiz_comercial`.
2. Execute um servidor local (necessário para carregar o `questions.json`):

```bash
cd quiz_comercial
python3 -m http.server 8080
```
3. Abra `http://localhost:8080/index.html` no navegador.
4. Informe seu nome, escolha o modo (Prática/Desafio) e jogue.

## Como editar/expandir o banco
- Edite `questions.json` e adicione novos objetos com os campos:
  `id`, `track` (Abordagem|Prospecção|Objeções|Negociação), `principle` (Influence|Power), `tags`, `text`, `options` (lista com 5), `correctIndex` (0..4) e `explanation`.
- IDs devem ser únicos. Quanto maior o banco, maior o tempo sem repetições.

## Liga Semanal
- Cada rodada soma pontos na chave da semana ISO (`YYYY-Www`).
- Você pode zerar a liga da semana pelo botão "Zerar liga desta semana".

## Ética e boas práticas
- As técnicas devem ser usadas para criar **valor real**, **transparência** e **benefício mútuo**.
- Evite escassez artificial, comparações agressivas e promessas sem evidências.

