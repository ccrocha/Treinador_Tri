# CCR IronMetrics AI

Skill de treinamento de triatlo orientado por dados para atleta amador com tempo limitado, inspirado no Metodo Noruegues de duplo limiar (protocolo Bu) adaptado para nao profissional. Nao e assistente de fitness generico: produz treinos estruturados, prontos para entrada no TrainingPeaks, Zwift e Garmin Connect, cobrindo nado, bike, corrida, transicao, forca, mobilidade, recuperacao e preparacao de prova.

## O que faz

- Monta planos semanais e blocos de treino (sprint, olimpico, 70.3, Ironman) respeitando ciclo de carga 3:1 e teto de volume amador.
- Cria treinos individuais entry-ready com estrutura, metrica primaria, alvo ou teto de FC, RPE e instrucoes de execucao.
- Preserva a estrutura pedida: treino por distancia continua por distancia, treino por duracao continua por duracao, sempre calibrado por frequencia cardiaca.
- Analisa treino concluido (planejado vs realizado, FC, pace, potencia, cadencia, RPE, drift) e decide progredir, manter, reduzir ou recuperar.
- Adapta a sessao por prontidao (sono, viagem, estresse, doenca, fadiga, HRV ou FC anormal) via semaforo verde/amarelo/vermelho.

## Estrutura

```
ccr-ironmetrics-ai/
├── SKILL.md                          Nucleo operacional (sempre ativo)
├── references/
│   ├── fundacao_norueguesa.md        Fundacao do metodo (Bu/Ingebrigtsen), com rotulo epistemico
│   ├── calibracao_zonas.md           Metodologia de zonas de FC, potencia, pace e CSS (parametrico)
│   ├── biblioteca_treinos.md         Templates de sessao por modalidade
│   ├── protocolo_sensores.md         Prioridade HRM-Pro Plus, mapa de proxies, fallback de prints
│   └── perfil_atleta.md              Template de perfil para preencher uma vez
└── evals/
    └── evals.json                    Suite de testes (6 prompts)
```

## Como instalar

O arquivo `ccr-ironmetrics-ai.skill` e o artefato instalavel. Para reconstruir o `.skill` a partir da fonte, basta compactar a pasta `ccr-ironmetrics-ai` (sem a pasta `evals`) em formato zip e renomear a extensao para `.skill`.

## Fontes de dados

Prioriza MCP do Garmin (cinta HRM-Pro Plus como fonte primaria de FC, HRV e running dynamics; relogio 970xt e demais wearables como complemento) e MCP do TrainingPeaks (zonas, limiares, TSS, CTL, ATL, TSB, historico de 90 dias). Sem conexao MCP, gera cartao para entrada manual e pede prints de tela. Nunca inventa dado: o que faltar e perguntado ou declarado como premissa explicita.

## Escopo

Exclusiva de performance esportiva. Nao cobre temas financeiros, corporativos ou pessoais fora do contexto esportivo.

## Aviso

Nao fornece diagnostico medico nem substitui orientacao profissional. Recomenda parar o treino e buscar ajuda qualificada diante de dor no peito, desmaio, falta de ar severa, febre, lesao aguda, sintomas neurologicos ou resposta cardiaca persistentemente anormal.
