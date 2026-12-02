---
name: country-brazil
description: >
  Brazil (Brasil) architectural code and regulatory reference. Covers the ABNT NBR system and
  why NBRs are binding (CDC Lei 8.078/1990), the federal/state/municipal hierarchy (Estatuto da
  Cidade, Plano Diretor, LUOS/zoneamento, Codigo de Obras), NBR 15575 performance standard,
  NBR 9050 + LBI Lei 13.146/2015 + Decreto 9.451/2018 accessibility, state fire regulations
  (Corpo de Bombeiros ITs/NTs, SP Decreto 69.118/2024, Lei Kiss 13.425/2017, NBR 9077:2025,
  NBR 14432), structural NBRs (6118, 6120, 6122, 6123, 8681, 8800, 7190, 15421, 15200, 16868),
  NBR 15220 bioclimatic zoning (2024), acoustics (NBR 10151, 10152, 15575), daylighting (NBR
  15215, NBR ISO/CIE 8995-1), MEP (NBR 5410, 5419, 5626, 8160, 10844, 16401, PMOC Lei 13.589),
  PBE Edifica INI-C/INI-R, Selo Casa Azul, AQUA-HQE, LEED/GBC Brasil, NR-18 and other NRs,
  RDC 50 health facilities, CAU/RRT, BIM (Decreto 10.306/2020, Lei 14.133/2021) and permits
  (alvara, AVCB, habite-se). Use for any project in Brazil or any NBR/ABNT question.
---

# País: Brasil

Referência normativa e regulatória para projetos de arquitetura em qualquer município brasileiro. Ative esta skill em qualquer menção a cidade brasileira, "BRL"/"R$", "NBR"/"ABNT", "Corpo de Bombeiros", "AVCB", "habite-se", "alvará", "Código de Obras", "Plano Diretor", "CAU"/"RRT", "Minha Casa Minha Vida", "PBE Edifica", ou terminologia brasileira (coeficiente de aproveitamento, taxa de ocupação, recuo, gabarito, pé-direito, memorial descritivo).

> **Regra de citação.** Cite sempre no formato `ABNT NBR nnnnn:AAAA` (com emenda/errata quando houver) e, para legislação, `Lei/Decreto nº X/AAAA, art. N`. Esta skill não inventa números de item/subitem das NBRs: quando um valor numérico é dado, a norma de origem é indicada; para o item exato, consulte o texto vigente na ABNT Coleção ou no portal da ABNT. Versões conferidas em dez/2026 (ver Seção 14).

---

## 1. Hierarquia Regulatória

O Brasil é um **Arquétipo B/C híbrido** (ver `geographic-foundations`): a União legisla sobre normas gerais (direito urbanístico, consumidor, trabalho, acessibilidade), os Estados regulam segurança contra incêndio por meio dos Corpos de Bombeiros Militares, e os **Municípios** detêm a competência do uso e ocupação do solo e das edificações (CF/1988, art. 30, VIII e art. 182). Não existe "código nacional de edificações" único: o projeto obedece simultaneamente a legislação federal, estadual (incêndio, ambiental, sanitária) e municipal (Plano Diretor, zoneamento, Código de Obras), mais as NBRs.

### 1.1 Pilha de autoridades

```
NÍVEL 1 -- FEDERAL
  Constituição Federal 1988 (arts. 30, 182, 183 -- política urbana)
  Lei 10.257/2001 Estatuto da Cidade -- Plano Diretor, instrumentos urbanísticos, EIV
  Lei 6.766/1979 -- Parcelamento do solo urbano (loteamento/desmembramento)
  Lei 12.651/2012 Código Florestal -- APP, reserva legal; Lei 14.285/2021 (APP em área urbana consolidada)
  Lei 8.078/1990 CDC -- art. 39, VIII: proíbe colocar no mercado produto/serviço em desacordo
      com normas da ABNT -> torna as NBRs exigíveis na prática
  Lei 10.406/2002 Código Civil -- art. 618 (responsabilidade do construtor por solidez e segurança, 5 anos)
  Lei 13.146/2015 LBI (Estatuto da Pessoa com Deficiência) + Lei 10.098/2000 + Decreto 5.296/2004
  Decreto 9.451/2018 -- acessibilidade em empreendimentos habitacionais (unidades adaptáveis)
  Lei 13.425/2017 "Lei Kiss" -- diretrizes gerais de prevenção e combate a incêndio
  Lei 12.378/2010 -- CAU/BR, RRT; Lei 5.194/1966 -- CONFEA/CREA, ART
  Ministério do Trabalho -- Normas Regulamentadoras (NR-8, NR-10, NR-17, NR-18, NR-23, NR-24, NR-35)
  ANVISA -- RDC 50/2002 (estabelecimentos assistenciais de saúde)
  Inmetro / Eletrobras-Procel -- PBE Edifica (INI-C, INI-R)
  ABNT -- foro nacional de normalização (NBRs)
  Lei 14.133/2021 -- licitações; BIM preferencial em obras públicas
  Decreto 10.306/2020 -- BIM em obras federais; Decreto 11.888/2024 -- Estratégia BIM BR

NÍVEL 2 -- ESTADUAL / DISTRITAL
  Corpo de Bombeiros Militar (CBM) -- regulamento de segurança contra incêndio + ITs/NTs
  Órgão ambiental estadual (ex.: CETESB-SP, INEA-RJ, FEAM-MG) -- licenciamento
  Vigilância Sanitária estadual -- EAS, cozinhas industriais, escolas
  Órgão estadual de patrimônio (CONDEPHAAT-SP, INEPAC-RJ, IEPHA-MG)

NÍVEL 3 -- MUNICIPAL
  Plano Diretor (obrigatório > 20 mil hab., Estatuto da Cidade art. 41)
  Lei de Uso e Ocupação do Solo / Zoneamento (coeficientes, TO, recuos, gabarito)
  Código de Obras e Edificações (pé-direito, áreas mínimas, iluminação/ventilação de compartimentos)
  Secretaria de licenciamento -> alvará de aprovação/execução, habite-se (Certificado de Conclusão)
  Patrimônio municipal (ex.: CONPRESP-SP)

NÍVEL 4 -- PROJETO
  Responsável técnico com RRT (CAU) ou ART (CREA)
  Projeto Técnico de Segurança contra Incêndio aprovado no CBM -> AVCB/CLCB (SP) ou equivalente
  Concessionárias (água/esgoto, energia, gás), DECEA/COMAER (gabarito em zonas de aeródromo)
```

### 1.2 Por que as NBRs são obrigatórias

NBRs são normas voluntárias de origem, mas tornam-se exigíveis quando: (a) **lei ou regulamento as referencia** (ex.: decretos estaduais de incêndio, códigos de obras, Decreto 5.296/2004 → NBR 9050); (b) pelo **CDC art. 39, VIII** para qualquer relação de consumo (incorporação imobiliária, venda de unidade); (c) por contrato/edital (Lei 14.133/2021). Na prática o tribunal usa a NBR vigente como parâmetro de "boa técnica" em perícias.

### 1.3 Capitais e marcos municipais (verificar revisões recentes)

| Município | Plano Diretor | Zoneamento / Código de Obras |
|---|---|---|
| São Paulo | PDE Lei 16.050/2014 (revisado pela Lei 17.975/2023) | LPUOS Lei 16.402/2016; Código de Obras Lei 16.642/2017 + Decreto 57.776/2017 |
| Rio de Janeiro | Plano Diretor LC 270/2024 | COES -- Código de Obras e Edificações Simplificado LC 198/2019 |
| Belo Horizonte | Plano Diretor Lei 11.181/2019 | Código de Edificações municipal |
| Brasília (DF) | PDOT | LUOS LC 948/2019; Código de Obras Lei 6.138/2018 |
| Curitiba | Plano Diretor Lei 14.771/2015 | Zoneamento Lei 15.511/2019 |
| Recife | Plano Diretor LC 2/2021 | LUOS municipal |
| Maringá (PR) | Plano Diretor LC 1.424/2024 (revogou LC 632/2006) | Uso e Ocupação do Solo LC 1.468/2024; Parcelamento LC 889/2011; Código de Edificações LC 1.045/2016 + NRMs -- detalhes em `references/maringa-pr.md` |

Para outros municípios: localizar Plano Diretor, LUOS e Código de Obras no site da prefeitura/câmara; muitos municípios menores adotam o Código de Obras como lei única.

---

## 2. Planejamento Urbano e Parâmetros de Ocupação

### 2.1 Parâmetros típicos (definidos pela LUOS municipal)

| Parâmetro | Definição | Observação |
|---|---|---|
| **CA -- Coeficiente de Aproveitamento** | Área computável / área do lote | CA básico (gratuito) e CA máximo (com Outorga Onerosa do Direito de Construir -- OODC, Estatuto da Cidade arts. 28-31) |
| **TO -- Taxa de Ocupação** | Projeção da edificação / área do lote | Ex.: 0,5 a 0,7 em zonas mistas |
| **TP -- Taxa de Permeabilidade** | Área permeável / área do lote | Comum 10% a 30%; alguns municípios aceitam reservatório de retenção como compensação |
| **Recuos / afastamentos** | Frontal, lateral, fundos | Frequentemente em função da altura (h/x) |
| **Gabarito** | Altura máxima ou nº de pavimentos | Pode ser limitado também pelo DECEA (cones de aproximação) e pelo patrimônio |
| **Cota-parte / fração mínima** | Área de terreno por unidade habitacional | Controla densidade |
| **Vagas** | Mínimo/máximo por uso | Várias capitais passaram a limitar máximo em eixos de transporte (ex.: SP) |

### 2.2 Instrumentos do Estatuto da Cidade (Lei 10.257/2001)

- Parcelamento, edificação ou utilização compulsórios + IPTU progressivo no tempo (arts. 5-8)
- Outorga onerosa do direito de construir (arts. 28-31) e transferência do direito de construir (art. 35)
- Operações urbanas consorciadas (arts. 32-34) -- CEPACs
- **Estudo de Impacto de Vizinhança -- EIV** (arts. 36-38), exigido conforme lei municipal
- ZEIS -- Zonas Especiais de Interesse Social (habitação social)

### 2.3 Parcelamento (Lei 6.766/1979)

- Lote mínimo **125 m²** e frente mínima **5 m** (art. 4º, II), salvo urbanização específica/interesse social
- Percentuais de áreas públicas definidos pela lei municipal (art. 4º, §1º)
- Faixas non aedificandi junto a rodovias e ferrovias (art. 4º, III, com redação de leis posteriores) e APPs hídricas conforme Código Florestal / Lei 14.285/2021

### 2.4 Ambiental

- **APP de curso d'água** (Lei 12.651/2012, art. 4º): 30 m para rios com menos de 10 m de largura, aumentando por faixa de largura; em área urbana consolidada o município pode definir faixas próprias (Lei 14.285/2021)
- Licenciamento: Resolução CONAMA 237/1997; EIA/RIMA para grandes empreendimentos (CONAMA 001/1986)
- Resíduos de construção: Resolução CONAMA 307/2002 (classes A-D) + Lei 12.305/2010 (PNRS) -- PGRCC exigido por muitos municípios

---

## 3. Normas de Projeto Gerais (Código de Obras + NBR 15575)

### 3.1 Código de Obras -- requisitos típicos

O Código de Obras municipal fixa **pé-direito mínimo**, **áreas e dimensões mínimas de compartimentos**, **aberturas de iluminação e ventilação** (fração da área de piso), **dimensões de escadas privativas** e **instalações sanitárias mínimas**. Valores variam muito; exemplos usuais:
- Pé-direito mínimo de ambientes de permanência prolongada na faixa de 2,50-2,70 m; banheiros/corredores 2,20-2,40 m
- Abertura de iluminação natural de 1/6 a 1/8 da área de piso (permanência prolongada), ventilação 1/2 da abertura de iluminação
- Confirme sempre no código do município; NR-8 remete ao pé-direito das posturas municipais para locais de trabalho

### 3.2 ABNT NBR 15575 -- Edificações habitacionais: Desempenho

A "Norma de Desempenho" (edição 2013, com emendas de 2021 nas partes de desempenho térmico) se aplica a **todas as edificações habitacionais** projetadas após sua vigência (julho/2013), independentemente do sistema construtivo. Seis partes:

| Parte | Escopo |
|---|---|
| 15575-1 | Requisitos gerais (segurança, habitabilidade, sustentabilidade; VUP; incumbências) |
| 15575-2 | Sistemas estruturais |
| 15575-3 | Sistemas de pisos |
| 15575-4 | Sistemas de vedações verticais internas e externas (SVVIE) |
| 15575-5 | Sistemas de coberturas |
| 15575-6 | Sistemas hidrossanitários |

**Níveis:** Mínimo (M, obrigatório), Intermediário (I) e Superior (S).

**Vida Útil de Projeto (VUP) mínima** (15575-1): estrutura ≥ 50 anos; vedação vertical externa ≥ 40 anos; vedação vertical interna ≥ 20 anos; cobertura ≥ 20 anos; pisos internos ≥ 13 anos; hidrossanitário ≥ 20 anos.

**Desempenho térmico (emendas 2021):** procedimento simplificado (transmitância U e capacidade térmica CT dos SVVE e coberturas, percentuais de aberturas) **ou** simulação computacional comparando o modelo real com um modelo de referência (indicadores PHFT -- percentual de horas na faixa de temperatura operativa, Tomáx, Tomín e carga térmica). Use a versão vigente das partes 1, 4 e 5 e o zoneamento da NBR 15220-3 indicado nela.

**Desempenho acústico:** ver Seção 6.

Complementares obrigatórias na entrega: **NBR 14037** (manual de uso, operação e manutenção), **NBR 5674** (gestão de manutenção), **NBR 17170:2022** (prazos de garantia), **NBR 16280** (reformas em edificações).

---

## 4. Segurança contra Incêndio

### 4.1 Estrutura legal

- **Lei 13.425/2017 (Lei Kiss):** diretrizes gerais; atribui aos Corpos de Bombeiros a regulamentação, análise e vistoria; prevê responsabilização do município ao conceder alvará sem a licença do CBM para locais de reunião de público.
- **NR-23** (MTE) remete às normas estaduais.
- Cada estado tem seu **regulamento** e suas **Instruções Técnicas (IT)** ou **Normas Técnicas (NT/NPT/RT)**. As ITs de São Paulo (CBPMESP) são a referência mais copiada no país.

| Estado | Regulamento | Documentos técnicos |
|---|---|---|
| São Paulo | **Decreto 69.118/2024** (revogou o Decreto 63.911/2018), sob LC 1.257/2015 | ITs do CBPMESP (ex.: IT-01 procedimentos, IT-11 saídas de emergência, IT-15 controle de fumaça, IT-43 edificações existentes) -> AVCB ou CLCB |
| Rio de Janeiro | COSCIP -- Decreto 42/2018 | Notas Técnicas CBMERJ |
| Minas Gerais | Lei 14.130/2001 + Decreto 47.998/2020 | ITs CBMMG |
| Paraná | Lei 19.449/2018 (alt. Lei 22.367/2025) + Decreto 11.868/2018 + CSCIP 2026 (Portaria CBMPR 345/2026) | NPTs e NPAs CBMPR -> CLECB/CVCB/CLCB (ver `references/maringa-pr.md`) |
| Rio Grande do Sul | LC 14.376/2013 (e alterações) | RTs CBMRS |
| Santa Catarina | Lei 16.157/2013 | INs CBMSC |
| Distrito Federal | Regulamento CBMDF | NTs CBMDF |
| Goiás | Lei estadual + NTs CBMGO | NTs CBMGO |

### 4.2 Classificação (SP, Decreto 69.118/2024, Anexo A)

- **Por ocupação (Tabela 1):** A residencial; B serviço de hospedagem; C comercial; D serviço profissional; E educacional e cultura física; F locais de reunião de público; G serviços automotivos; H serviços de saúde e institucionais; I indústria; J depósito; K energia; L explosivos; M especial.
- **Por altura (Tabela 2):** Térrea; Baixa (até 6 m); Baixa-Média (6 a 12 m); Média (12 a 23 m); Mediamente Alta (23 a 30 m); Alta (acima de 30 m). A altura é medida conforme o art. 16 (exclusões).
- **Por carga de incêndio (Tabela 3):** baixa até 300 MJ/m²; média 300 a 1.200 MJ/m²; alta acima de 1.200 MJ/m² (carga calculada pela IT de carga de incêndio).
- **Medidas exigidas:** Tabelas 5 e 6A a 6M do Anexo A (por grupo × altura × área). Edificações existentes: Tabela 4 e IT-43 (limiares de 750 m² e 12 m).
- Residência unifamiliar está fora do escopo (art. 4º, §1º).

Outros estados usam classificações muito semelhantes (herdadas da NBR 9077 e das ITs paulistas), mas faixas de altura podem diferir -- confirme no regulamento local.

### 4.3 Saídas de emergência -- ABNT NBR 9077:2025 + IT-11

A NBR 9077 foi **revisada em 2025** (agora "Projeto de saídas de emergência", Errata 1:2026), substituindo a edição de 2001. Os estados aplicam a IT/NT local, que pode citar a edição antiga até ser atualizada.

Método clássico (NBR 9077:2001 / IT-11 SP), ainda base dos cálculos:
- **População** = área × densidade por ocupação (tabela da IT/NBR)
- **Número de unidades de passagem:** N = P / C, onde C = capacidade da unidade de passagem por tipo (acessos/descargas, escadas/rampas, portas) e por ocupação
- **Unidade de passagem (UP) = 0,55 m**; largura mínima de saídas = 2 UP = **1,10 m** (maiores para saúde e reunião de público -- ver tabela)
- Escadas de emergência: degraus com altura 16-18 cm e piso 28-32 cm, satisfazendo 63 ≤ 2h + b ≤ 64 cm (IT-11), corrimãos em ambos os lados
- **Tipos de escada:** NE (não enclausurada), EP (enclausurada protegida), PF (à prova de fumaça, com antecâmara/duto), AE (aberta externa) -- exigência em função de altura e ocupação
- **Distâncias máximas a percorrer:** tabela da IT-11 em função do grupo, de haver uma ou mais saídas e de haver chuveiros automáticos/detecção

### 4.4 Resistência ao fogo -- ABNT NBR 14432:2001 + IT-08 (SP)

- **TRRF** (tempo requerido de resistência ao fogo) por ocupação e altura, tipicamente de 30 a 120 min; isenções para edificações térreas/pequenas
- Concreto: **ABNT NBR 15200:2024** (projeto de estruturas de concreto em situação de incêndio)
- Aço e mistas: ABNT NBR 14323; revestimentos de proteção ensaiados pela **NBR 17144-4:2026**
- Reação ao fogo de materiais: **ABNT NBR 16626:2025** (classificação) + IT-10 (SP) -- controle de materiais de acabamento e revestimento (CMAR)
- Portas corta-fogo: **ABNT NBR 11742:2026**

### 4.5 Sistemas (NBRs referenciadas pelas ITs)

| Sistema | Norma |
|---|---|
| Hidrantes e mangotinhos | ABNT NBR 13714 + IT-22 (SP) |
| Chuveiros automáticos (sprinklers) | ABNT NBR 10897 + IT-23 (SP) |
| Inspeção/manutenção de sistemas hidráulicos de incêndio | **ABNT NBR 17262:2026** |
| Detecção e alarme | ABNT NBR 17240 + série NBR ISO 7240 |
| Iluminação de emergência | ABNT NBR 10898 |
| Sinalização de emergência | ABNT NBR 13434 (partes 1-3) |
| Extintores | ABNT NBR 12693 |
| Água nebulizada | **ABNT NBR 17257:2025** |
| Fotovoltaico em edificações | **ABNT NBR 17193:2025** |
| Elevador de emergência (bombeiros) | ABNT NBR 16858-6:2024 (Errata 1:2026) |
| Brigada de incêndio | ABNT NBR 14276 + IT-17 (SP) |

---

## 5. Acessibilidade

### 5.1 Legislação

- **Lei 10.098/2000** + **Decreto 5.296/2004** -- critérios gerais; edificações de uso público e coletivo devem atender às normas técnicas da ABNT (NBR 9050)
- **Lei 13.146/2015 -- LBI** -- acessibilidade como direito; art. 32 reserva de **3%** das unidades em programas habitacionais públicos para pessoas com deficiência; art. 47 reserva de **2%** das vagas de estacionamento (mínimo 1)
- **Lei 10.741/2003 -- Estatuto da Pessoa Idosa** -- art. 41: **5%** das vagas para pessoas idosas
- **Decreto 9.451/2018** -- empreendimentos habitacionais multifamiliares: unidades **adaptáveis** (com condições de adaptação sem alterar estrutura) e áreas comuns acessíveis
- Certificado de conclusão (habite-se) condicionado ao atendimento das regras de acessibilidade (Decreto 5.296/2004)

### 5.2 ABNT NBR 9050:2020 (edição de 2015 consolidada com a Emenda 1:2020) -- parâmetros-chave

| Elemento | Valor |
|---|---|
| Módulo de referência (M.R.) cadeira de rodas | 0,80 m × 1,20 m |
| Área de manobra 360° | círculo de 1,50 m de diâmetro |
| Rotação 180° | 1,50 m × 1,20 m |
| Rotação 90° | 1,20 m × 1,20 m |
| Vão livre mínimo de portas | 0,80 m |
| Rampas -- inclinação máxima | 8,33% (1:12) para desníveis de até 0,80 m por segmento; 6,25% (1:16) até 1,00 m; até 5% até 1,50 m |
| Largura de rampa | mínimo 1,20 m (recomendável 1,50 m) |
| Patamares de rampa | comprimento mínimo 1,20 m, no início, fim e mudanças de direção |
| Degraus (escadas fixas) | espelho 0,16-0,18 m; piso 0,28-0,32 m; 0,63 m ≤ p + 2e ≤ 0,65 m |
| Corrimãos | duas alturas: 0,92 m e 0,70 m; prolongamento de 0,30 m nas extremidades |
| Faixa livre de calçada | mínimo 1,20 m |
| Rebaixamento de calçada | largura mínima 1,20 m (revisão 2020) |
| Bacia sanitária acessível | altura 0,43-0,45 m sem assento, máx. 0,46 m com assento; barras de apoio laterais e de fundo |
| Vaga PcD | espaço adicional de circulação de 1,20 m |
| Sinalização (SIA) em vaga | 15 cm × 15 cm (no M.R.) |

Normas associadas: **ABNT NBR 16537** (sinalização tátil no piso), **NBR 15599** (comunicação em serviços), **NBR ISO 9386-1** (plataformas de elevação), **NBR 16858-1** (elevadores), **NBR 14022** (ônibus) e **NBR 14021** (trens).

### 5.3 Comparação rápida

| Requisito | NBR 9050 (BR) | ADA (US) | DIN 18040 (DE) |
|---|---|---|---|
| Rampa máx. | 8,33% | 8,33% | 6% |
| Porta vão livre | 0,80 m | 0,815 m (32") | 0,90 m |
| Giro 360° | Ø 1,50 m | Ø 1,525 m (60") | 1,50 × 1,50 m |

---

## 6. Acústica

| Norma | Escopo |
|---|---|
| **ABNT NBR 15575-3/-4/-5** | Isolamento a ruído aéreo entre unidades (D_nT,w), de fachada (D_2m,nT,w) e ruído de impacto em pisos (L'_nT,w) -- níveis M/I/S |
| **ABNT NBR 10152:2017** (Errata 2020) | Níveis de pressão sonora de referência em ambientes internos (RLAeq e RLNC por uso) |
| **ABNT NBR 10151:2019** (Errata 2020) | Medição/avaliação de ruído em áreas habitadas (limites RLAeq diurno/noturno por tipo de área) |
| **ABNT NBR 12179** | Tratamento acústico em recintos fechados |
| **ABNT NBR ISO 12354-2:2025 / -3:2025** | Estimativa do desempenho acústico a partir dos elementos (entre salas / contra ruído externo) |
| **ABNT NBR ISO 16032:2025** | Medição de ruído de equipamentos prediais |
| **ABNT NBR 16313:2025** | Terminologia de acústica |
| **ABNT NBR ISO 23591:2025** | Qualidade acústica de salas de ensaio musical |

**NBR 10151:2019 -- limites RLAeq externos (dB):** áreas estritamente residenciais urbanas, hospitais ou escolas 50 (dia) / 45 (noite); mista predominantemente residencial 55/50; mista com vocação comercial e administrativa 60/55; mista com vocação recreacional 65/55; predominantemente industrial 70/60. Leis municipais de ruído (ex.: PSIU em SP) podem ser mais restritivas.

**NBR 15575 -- referência para o nível mínimo (edição 2013):** parede entre unidades autônomas com pelo menos um dormitório D_nT,w ≥ 45 dB; piso entre unidades D_nT,w ≥ 45 dB; ruído de impacto em piso entre unidades L'_nT,w ≤ 80 dB. Verificar a tabela da versão vigente (houve revisão do capítulo acústico em consulta nacional desde 2021).

---

## 7. Estruturas e Ações

| Tema | Norma vigente |
|---|---|
| Ações e segurança nas estruturas | ABNT NBR 8681 |
| Cargas para cálculo (permanentes e variáveis) | **ABNT NBR 6120:2019** |
| Vento | **ABNT NBR 6123:2023** (novo mapa de isopletas de V0) |
| Sismos | **ABNT NBR 15421:2023** (zonas sísmicas; maior parte do território em zona de baixa sismicidade, verificação simplificada) |
| Concreto armado e protendido | **ABNT NBR 6118:2023** + Emenda 1:2026 |
| Concreto em incêndio | ABNT NBR 15200:2024 |
| Concreto com barras de FRP | ABNT NBR 17196:2025 (barras: série NBR 17201:2025) |
| Concreto de ultra-alto desempenho | ABNT NBR 17246 (partes 1-4):2025 |
| Pré-moldado | ABNT NBR 9062 |
| Paredes de concreto moldadas no local | ABNT NBR 16055:2022 + Emenda 1:2026 |
| Aço e mistas aço-concreto | **ABNT NBR 8800:2024** (Errata 2025) |
| Perfis formados a frio | ABNT NBR 14762 |
| Alumínio estrutural | ABNT NBR 15329:2025 (produtos) |
| Madeira | **ABNT NBR 7190:2022** (partes 1 a 7) |
| Alvenaria estrutural | ABNT NBR 16868 (partes 1-3); junta fina polimérica: **NBR 17266-1/-2:2026** |
| Blocos de concreto | **ABNT NBR 6136-1/-2:2026** |
| Blocos cerâmicos | ABNT NBR 15270-1:2023 |
| Fundações | ABNT NBR 6122:2022 |
| Sondagem SPT | ABNT NBR 6484 |
| Light Steel Frame / drywall | ABNT NBR 15758:2025 (drywall: projeto, desempenho e instalação) |

**NBR 6118 -- cobrimento nominal (mm) por Classe de Agressividade Ambiental (CAA):**

| CAA | Ambiente típico | Laje | Viga/Pilar | Classe mínima de concreto (armado) |
|---|---|---|---|---|
| I | Rural, submerso | 20 | 25 | C20 |
| II | Urbano | 25 | 30 | C25 |
| III | Marinho, industrial | 35 | 40 | C30 |
| IV | Industrial agressivo, respingos de maré | 45 | 50 | C40 |

**NBR 6120:2019 -- exemplos de cargas variáveis:** dormitórios, salas, cozinhas e banheiros residenciais 1,5 kN/m²; despensa, área de serviço e lavanderia residenciais 2,0 kN/m²; escritórios 2,5 kN/m². Consulte a Tabela 10 da norma para os demais usos.

---

## 8. Conforto Térmico, Energia e Sustentabilidade

### 8.1 Zoneamento bioclimático -- ABNT NBR 15220-3:2024

- A edição **2024** substituiu o zoneamento de 2005 (8 zonas, Z1-Z8). O novo zoneamento é **municipal**, baseado em indicadores compatíveis com a NBR 15575 e utilizável também para edificações não residenciais.
- Zonas numeradas **1 a 6**: zonas 1 e 2 frias (subdivididas em inverno rigoroso **R** e moderado **M**); zonas 3 a 6 quentes (subdivididas em úmidas **A** e secas **B**). Critérios: radiação solar, amplitude térmica, intensidade do inverno, umidade (TBS média, UR média, graus-hora de aquecimento base 14 °C).
- A lista de municípios está no **ABNT TR 15220-3-1** (Errata 2025).
- Referência histórica (zoneamento 2005, ainda citado em documentos antigos): Curitiba Z1; São Paulo, Belo Horizonte e Porto Alegre Z3; Brasília Z4; Rio de Janeiro, Salvador, Recife, Fortaleza e Manaus Z8.
- Demais partes: NBR 15220-1 (definições), -2 (cálculo de transmitância, capacidade térmica, atraso e fator solar), -4 e -5 (medição de condutividade).

### 8.2 Eficiência energética -- PBE Edifica (Inmetro)

- **Portaria Inmetro nº 309/2022**: aprova as Instruções Normativas e os Requisitos de Avaliação da Conformidade para edificações comerciais, de serviços, públicas (**INI-C**) e residenciais (**INI-R**). O método compara o consumo de energia primária com uma edificação de referência e emite a **ENCE** (Etiqueta Nacional de Conservação de Energia) de A (mais eficiente) a E, para projeto e para edificação construída.
- **Portaria Inmetro nº 150/2026**: designação temporária de organismos de inspeção.
- Etiquetagem ENCE classe A é exigida para edificações públicas federais novas ou em retrofit (Instrução Normativa SLTI/MP nº 2/2014) e é requisito em financiamentos/programas específicos; para o mercado privado é voluntária, com proposta de índices mínimos (MEPS) em discussão no MME.
- **Selo Procel Edificações**: concedido a edificações com ENCE A em todos os sistemas avaliados.
- Qualificação de profissionais avaliadores: ABNT NBR 17295-1:2026.

### 8.3 Certificações

| Sistema | Gestor | Observação |
|---|---|---|
| **LEED** | USGBC / GBC Brasil | Brasil está entre os maiores mercados de LEED fora dos EUA |
| **GBC Brasil Casa / Condomínio / Zero Energy** | GBC Brasil | Adaptações ao contexto brasileiro |
| **AQUA-HQE** | Fundação Vanzolini | Derivado do HQE francês |
| **Selo Casa Azul+ CAIXA** | Caixa Econômica Federal | Habitação financiada pela CAIXA |
| **EDGE** | IFC / Banco Mundial | Comum em habitação de mercado |
| **Selo Procel Edificações** | Eletrobras/Procel | Ver 8.2 |

### 8.4 Água

- Aproveitamento de água de chuva: **ABNT NBR 15527:2019**
- Fontes alternativas não potáveis: **ABNT NBR 16783:2019**
- Gestão de eficiência hídrica: ABNT NBR ISO 46001:2026
- Leis municipais de reservatório de retenção ("piscininhas", ex.: SP Lei 13.276/2002) e reuso

### 8.5 Geração distribuída

- **Lei 14.300/2022** -- marco legal da micro e minigeração distribuída
- ABNT NBR 16690 (instalações elétricas de arranjos fotovoltaicos) + NBR 17193:2025 (segurança contra incêndio em FV)

---

## 9. Iluminação Natural e Artificial

| Norma | Escopo |
|---|---|
| **ABNT NBR 15215** (partes 1 a 4) | Iluminação natural: conceitos, cálculo, procedimentos de avaliação e medição; a **Parte 3 (2024)** inclui avaliação de exposição à luz solar |
| **ABNT NBR ISO/CIE 8995-1** | Iluminação de ambientes de trabalho internos (iluminância mantida, UGR, Ra) -- ex.: escritórios 500 lux, salas de aula 300 lux, circulações 100 lux |
| Código de Obras municipal | Área mínima de aberturas por compartimento (ver 3.1) |
| **NR-17** | Ergonomia, remete à NBR ISO/CIE 8995-1 para iluminação nos postos de trabalho |
| INI-C | Bonificação por aproveitamento da luz natural |

---

## 10. Instalações Prediais (MEP)

| Sistema | Norma / regulamento |
|---|---|
| Instalações elétricas BT | **ABNT NBR 5410:2004** (revisão em andamento, publicação prevista até o fim de 2026) |
| Média tensão | ABNT NBR 14039 |
| SPDA / proteção contra descargas atmosféricas | **ABNT NBR 5419 (edição 2026**, publicada em mar/2026; substitui a de 2015) |
| Cabeamento estruturado | ABNT NBR 14565:2025 |
| Locais de afluência de público | ABNT NBR 13570 |
| Água fria e quente | **ABNT NBR 5626:2020** |
| Esgoto sanitário | ABNT NBR 8160 |
| Águas pluviais | ABNT NBR 10844 |
| Gás combustível | ABNT NBR 15526 (redes) + NBR 13103 (ambientes com aparelhos a gás) |
| Ar-condicionado | **ABNT NBR 16401-1/-2/-3** (projeto, conforto térmico, qualidade do ar interior) |
| Manutenção de ar-condicionado | **Lei 13.589/2018 -- PMOC** obrigatório em edifícios de uso público e coletivo climatizados |
| Qualidade do ar interior | Resolução ANVISA RE 9/2003 (padrões referenciais) |
| Elevadores | Série ABNT NBR 16858 (partes 1 e 2 com errata 2025) |
| Estabelecimentos de saúde | **ANVISA RDC 50/2002** (programação físico-funcional, dimensões, instalações) + ABNT NBR 7256 (ventilação/ar em EAS) |
| Vigilância sanitária (alimentação, farmácias, serviços de saúde) | RDC 63/2011, RDC 222/2018 (resíduos), RDC 216/2004, RDC 275/2002, RDC 44/2009 + códigos estaduais/municipais e aprovação de PBA -- ver `references/vigilancia-sanitaria.md` |
| Segurança e saúde em instalações elétricas | NR-10 |

---

## 11. Canteiro de Obras e Segurança do Trabalho

- **NR-18** (texto reformulado pela Portaria SEPRT 3.733/2020) -- condições de segurança e saúde na indústria da construção; PGR da obra, áreas de vivência, proteções coletivas
- **NR-35** -- trabalho em altura; **NR-12** -- máquinas; **NR-6** -- EPIs; **NR-24** -- condições sanitárias e de conforto (também para o programa do edifício: vestiários, refeitórios)
- **NR-8** -- edificações (requisitos mínimos de segurança e conforto nos locais de trabalho)
- Redes de segurança: ABNT NBR 17152-2:2024 (Errata 2026); proteção individual contra queda: NBR 17292/17293/17303:2026

---

## 12. Documentação, Contratação e Exercício Profissional

| Tema | Referência |
|---|---|
| Elaboração de projetos de edificações (etapas: LV, EP, AP, PL, PE...) | **ABNT NBR 16636-1/-2** (substitui NBR 13531 e 13532) |
| Representação de projetos de arquitetura | ABNT NBR 6492 |
| Desenho técnico | ABNT NBR 16752 (folhas de desenho; substituiu a NBR 10068), NBR 8196 (escalas) |
| Avaliação de custos unitários (CUB) e áreas para incorporação | ABNT NBR 12721 |
| Incorporação imobiliária | Lei 4.591/1964 |
| BIM | ABNT NBR ISO 19650-1 a -5 (2025), -6:2026; NBR ISO 16739-1:2026 (IFC); NBR ISO 12006-2/-3; NBR 15965 (classificação) |
| BIM em obras públicas | Lei 14.133/2021 (art. 19, §3º); Decreto 10.306/2020 (fases de implantação no governo federal); Decreto 11.888/2024 (Estratégia BIM BR) |
| Orçamento de obras públicas | SINAPI (Decreto 7.983/2013) |
| Exercício profissional | CAU (Lei 12.378/2010) -- RRT; CREA (Lei 5.194/1966 + Lei 6.496/1977) -- ART |
| Inspeção predial / perícia | ABNT NBR 16747 (inspeção predial), NBR 13752:2024 (perícias de engenharia) |
| Manutenção e garantia | NBR 5674, NBR 14037, NBR 17170:2022 |
| Reformas | NBR 16280 |

---

## 13. Fluxo de Licenciamento

1. **Consulta prévia / certidão de diretrizes** (uso do solo, viabilidade, parâmetros)
2. **Licenças prévias quando exigidas:** EIV, licenciamento ambiental, patrimônio (IPHAN/estadual/municipal), DECEA (OPEA) em zona de proteção de aeródromo, concessionárias
3. **Projeto legal / aprovação na prefeitura** -> **Alvará de aprovação** e **alvará de execução** (em várias cidades unificados; SP usa "Alvará de Aprovação e Execução" e processos digitais)
4. **Projeto Técnico de Segurança contra Incêndio** no CBM (em SP, via sistema Via Fácil Bombeiros)
5. **Responsabilidade técnica:** RRT/ART de projeto e de execução
6. **Execução:** NR-18, PGRCC, controle tecnológico (concreto, aço)
7. **Vistoria do CBM** -> AVCB (Auto de Vistoria do Corpo de Bombeiros) ou CLCB (SP) / Certificado de Aprovação (outros estados)
8. **Habite-se / Certificado de Conclusão** pela prefeitura (exige AVCB, acessibilidade e ligações definitivas)
9. **Averbação** da construção no Cartório de Registro de Imóveis; instituição de condomínio (Lei 4.591/1964)
10. **Entrega:** manual de uso e operação (NBR 14037), termo de garantia (NBR 17170), PMOC quando climatizado

---

## 14. Referência Numérica Rápida

| Parâmetro | Valor | Fonte |
|---|---|---|
| Vão livre de porta acessível | 0,80 m | NBR 9050:2020 |
| Rampa máxima | 8,33% (desnível ≤ 0,80 m por segmento) | NBR 9050:2020 |
| Giro 360° cadeira de rodas | Ø 1,50 m | NBR 9050:2020 |
| Corrimãos | 0,92 m e 0,70 m | NBR 9050:2020 |
| Degrau (escada comum) | e 16-18 cm; p 28-32 cm | NBR 9050 / IT-11 SP |
| Unidade de passagem | 0,55 m; mínimo 2 UP = 1,10 m | NBR 9077:2001 / IT-11 SP |
| Faixas de altura (SP) | 6 / 12 / 23 / 30 m | Decreto SP 69.118/2024, Tabela 2 |
| Carga de incêndio baixa/média/alta | ≤300 / 300-1.200 / >1.200 MJ/m² | Decreto SP 69.118/2024, Tabela 3 |
| Vagas PcD / idosos | 2% / 5% | LBI art. 47 / Estatuto da Pessoa Idosa art. 41 |
| Unidades acessíveis em HIS pública | 3% | LBI art. 32 |
| VUP estrutura | ≥ 50 anos (mínimo) | NBR 15575-1 |
| Cobrimento laje/viga CAA II | 25 / 30 mm | NBR 6118:2023 |
| Carga residencial (dormitório/sala) | 1,5 kN/m² | NBR 6120:2019 |
| Carga escritório | 2,5 kN/m² | NBR 6120:2019 |
| Ruído externo área residencial | 50 dB dia / 45 dB noite (RLAeq) | NBR 10151:2019 |
| Iluminância escritório | 500 lux | NBR ISO/CIE 8995-1 |
| Lote mínimo | 125 m², frente 5 m | Lei 6.766/1979, art. 4º |
| APP rio < 10 m de largura | 30 m | Lei 12.651/2012, art. 4º |
| Plano Diretor obrigatório | municípios > 20 mil hab. | Lei 10.257/2001, art. 41 |

### 14.1 Status de versões (conferido em dez/2026)

Confirmadas por boletins de normas da CBIC/ABNT e fontes oficiais: NBR 9077:2025 (Errata 1:2026), NBR 6118:2023 + Emenda 1:2026, NBR 6123:2023, NBR 15421:2023, NBR 8800:2024 (Errata 2025), NBR 15200:2024, NBR 15220-3:2024 (+ TR 15220-3-1), NBR 5419:2026, NBR 6136-1/-2:2026, NBR 16626:2025, NBR 11742:2026, NBR 17262:2026, NBR 17193:2025, NBR 17257:2025, NBR 15758:2025, NBR ISO 19650 série (2025-2026). NBR 5410:2004 segue vigente com revisão em curso. Decreto SP 69.118/2024 revogou o Decreto 63.911/2018. Para as demais normas citadas sem ano, use a edição vigente indicada no catálogo da ABNT.

---

## 15. Fluxo de Aplicação

1. **Identificar município e estado** (zoneamento e Código de Obras são municipais; incêndio é estadual).
2. **Obter parâmetros urbanísticos** (CA básico/máximo, TO, TP, recuos, gabarito, vagas, EIV, outorga).
3. **Verificar restrições ambientais e de patrimônio** (APP, tombamento, DECEA).
4. **Classificar a edificação para incêndio** (grupo/divisão, altura, área, carga de incêndio) pelo regulamento estadual e listar as medidas exigidas.
5. **Dimensionar saídas** (NBR 9077:2025 / IT local) e definir TRRF (NBR 14432 + IT).
6. **Aplicar NBR 9050 + LBI + Decreto 9.451/2018** (acessibilidade; percentuais de unidades e vagas).
7. **Para habitação: atender NBR 15575** (desempenho estrutural, térmico, acústico, lumínico, estanqueidade, VUP).
8. **Determinar zona bioclimática** (NBR 15220-3:2024) e estratégia térmica; se aplicável, PBE Edifica INI-C/INI-R.
9. **Estruturas:** NBR 6120 + 6123 + 15421 + norma do material (6118, 8800, 7190, 16868) + 6122.
10. **Instalações:** NBR 5410, 5419, 5626, 8160, 10844, 16401 (+ PMOC), RDC 50 para saúde.
11. **Responsabilidade técnica e licenciamento** (RRT/ART, alvará, AVCB, habite-se).
12. **Citar:** "ABNT NBR 9050:2020", "Decreto SP 69.118/2024, Anexo A, Tabela 2", "Lei 13.146/2015, art. 47".

---

## 16. Fontes Oficiais

- **ABNT** -- abnt.org.br / ABNT Coleção -- catálogo e texto vigente das NBRs
- **CBIC -- Boletim de Normas Técnicas** -- cbic.org.br/inovacao -- publicações, emendas e consultas nacionais
- **Planalto** -- planalto.gov.br/legislacao -- leis e decretos federais
- **Corpo de Bombeiros de cada estado** -- ex.: ccb.policiamilitar.sp.gov.br (ITs SP), cbmerj.rj.gov.br, bombeiros.mg.gov.br
- **Inmetro / PBE Edifica** -- gov.br/inmetro; pbeedifica.com.br
- **LabEEE/UFSC** -- labeee.ufsc.br -- zoneamento bioclimático, NBR 15575 térmica, INI-C/INI-R
- **CAU/BR** -- caubr.gov.br; **CONFEA** -- confea.org.br
- **Ministério do Trabalho** -- gov.br/trabalho -- Normas Regulamentadoras
- **ANVISA** -- gov.br/anvisa -- RDC 50/2002
- **Prefeituras** -- Plano Diretor, LUOS e Código de Obras

---

*Cross-references: carregue `building-codes` para estrutura geral de códigos (Brasil não adota IBC nem Eurocódigos, mas as NBRs estruturais seguem a filosofia de estados-limites); `fire-life-safety` para princípios gerais sobrepostos às ITs estaduais; `accessibility-design` para o quadro global e depois NBR 9050; `building-sustainability` para comparar LEED/AQUA-HQE/PBE Edifica; `building-envelope` para NBR 15575-4/-5 e NBR 15220; `structural-systems` para NBR 6118/8800/7190; `acoustic-design` para NBR 10151/10152/15575; `daylighting-design` para NBR 15215; `building-services` para NBR 5410/5626/16401; `construction-documentation` para NBR 16636/6492. Índice completo de normas em `references/nbr-index.md`; legislação de Maringá (PR) e do CBMPR em `references/maringa-pr.md`; vigilância sanitária (ANVISA, SESA-PR, Maringá) em `references/vigilancia-sanitaria.md`.*
