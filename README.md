# Bicycle saddle and seatpost: 3D modelling in Solid Edge

Project for the **Technical Drawing and Geometric Modelling** course of the BSc in Electronics Engineering at Instituto Superior Técnico (IST), 2023/2024, 1st semester.

Complete model of a **bicycle saddle and seatpost assembly**: every part, the assembly and the standard technical drawings (sections, dimensioning and an assembly drawing with a parts list).

<p align="center">
  <img src="imagens/vista-3d.png" alt="Isometric view of the assembly" width="320">
</p>

## Assembly

| # | Part | Material | Qty | Mass |
|---|------|----------|-----|------|
| 1 | Seatpost (P6) | Aluminium 1060 | 1 | 0.707 kg |
| 2 | Clamp (P5) | Aluminium 1060 | 2 | 0.020 kg |
| 3 | Rubber part (P4) | Silicone | 2 | 0.009 kg |
| 4 | Aluminium part (P3) | Aluminium 1060 | 2 | 0.015 kg |
| 5 | Saddle (P2) | Nylon | 1 | 0.110 kg |
| 6 | Hex bolt M8×1×35 (standard part) | Steel 8.8 | 2 | — |

Seatpost length: 400 mm · Diameter: 30 mm

## Technical drawings

**Assembly drawing (P8)**, with section A-A and the parts list:

![Assembly drawing](imagens/P8-desenho-de-conjunto.png)

| Clamp, with sections (P5) | Seatpost, dimensioned (P6) | Rubber part (P4) |
|---|---|---|
| ![P5](imagens/P5-suporte-cortes.png) | ![P6](imagens/P6-espigao-cotagem.png) | ![P4](imagens/P4-peca-de-borracha.png) |

The original PDFs are in [`desenhos/`](desenhos).

## Structure

```
modelos-3d/     Parts (.par) and assembly (.asm) in Solid Edge
desenhos/       Technical drawings (PDF)
exercicios/     Course exercises: OT1 (bottle) and OT2 (bolted flange)
imagens/        Images used in this README
```

To open the models, use **Solid Edge** (there is a free Student Edition) and open `modelos-3d/P7 110218.asm`. The file names in `modelos-3d/` are the original ones, because the assembly refers to the parts by name.

## Tools and skills

- Solid Edge: part, surface and constrained assembly modelling
- Technical drawing: views, sections, dimensioning, assembly drawing and parts list
- Standard parts (bolts, nuts and washers)

## Author

Miguel Duarte, BSc in Electronics Engineering, Instituto Superior Técnico
