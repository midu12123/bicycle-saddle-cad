# Selim e espigão de bicicleta — Modelação 3D em Solid Edge

Projeto da unidade curricular **Desenho e Modelação Geométrica** da Licenciatura em Engenharia Eletrónica (LEE) do Instituto Superior Técnico, em 2023/2024 (1.º semestre).

Modelação completa de um conjunto **selim + espigão de bicicleta**: desenho de cada peça, montagem do conjunto e desenhos técnicos normalizados (cortes, cotagem e desenho de conjunto com lista de peças).

<p align="center">
  <img src="imagens/vista-3d.png" alt="Vista isométrica do conjunto" width="320">
</p>

## Conjunto

| # | Peça | Material | Qtd. | Massa |
|---|------|----------|------|-------|
| 1 | Espigão (P6) | Alumínio 1060 | 1 | 0,707 kg |
| 2 | Suporte (P5) | Alumínio 1060 | 2 | 0,020 kg |
| 3 | Peça de borracha (P4) | Silicone | 2 | 0,009 kg |
| 4 | Peça em alumínio (P3) | Alumínio 1060 | 2 | 0,015 kg |
| 5 | Selim (P2) | Nylon | 1 | 0,110 kg |
| 6 | Parafuso sextavado M8×1×35 (normalizado) | Aço 8.8 | 2 | — |

Comprimento do espigão: 400 mm · Diâmetro: 30 mm

## Desenhos técnicos

**Desenho de conjunto (P8)**, com corte A-A e lista de peças:

![Desenho de conjunto](imagens/P8-desenho-de-conjunto.png)

| Suporte, com cortes (P5) | Espigão, com cotagem (P6) | Peça de borracha (P4) |
|---|---|---|
| ![P5](imagens/P5-suporte-cortes.png) | ![P6](imagens/P6-espigao-cotagem.png) | ![P4](imagens/P4-peca-de-borracha.png) |

Os PDFs originais estão em [`desenhos/`](desenhos).

## Estrutura

```
modelos-3d/     Peças (.par) e montagem (.asm) em Solid Edge
desenhos/       Desenhos técnicos em PDF
exercicios/     Exercícios da cadeira: OT1 (garrafa) e OT2 (flange com ligação aparafusada)
imagens/        Imagens usadas neste README
```

Para abrir os modelos, usa o **Solid Edge** (há uma Student Edition gratuita) e abre `modelos-3d/P7 110218.asm`. Os nomes dos ficheiros em `modelos-3d/` são os originais, porque a montagem os referencia pelo nome.

## Ferramentas e competências

- Solid Edge: modelação de peças, superfícies e montagens com restrições
- Desenho técnico: vistas, cortes, cotagem, desenho de conjunto e lista de peças
- Utilização de peças normalizadas (parafusos, porcas e anilhas)

## Autor

Miguel Duarte, Licenciatura em Engenharia Eletrónica (LEE) do Instituto Superior Técnico
