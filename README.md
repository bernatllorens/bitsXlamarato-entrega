# PEG-ALS: quan és el moment de la gastrostomia en l'ELA?

bitsXlaMarató 2026, Repte 1.

## El problema

Moltes persones amb ELA acaben necessitant una **gastrostomia (PEG)** per alimentar-se i **ventilació no
invasiva (VNI)** per respirar. Si la respiració empitjora abans, la gastrostomia és més arriscada. Per això
importa saber **quina de les dues arribarà primer**.

## La solució

Una aplicació web que, a cada visita, estima què pot passar en els **pròxims 6 mesos**: si arribarà primer la
PEG o la VNI, i si el marge per fer la gastrostomia s'està tancant.

- **Metge:** registra les visites i veu la predicció, l'evolució i què hi ha influït.
- **Pacient:** registra com es troba i veu la seva evolució, sense prediccions.
- **Administrador:** crea els comptes dels metges.

## Provar-la

Cal tenir Docker.

```bash
cd peg-app
cp .env.example .env
docker compose up --build
```

Quan estigui engegada, en un altre terminal i des de `peg-app/`, crea les dades de demostració:

```bash
docker compose exec backend python -m app.seed_demo
```

Obre http://localhost:5173 i entra com a `metge`, `pacient` o `admin` (la contrasenya és el mateix nom).
Els pacients de la demostració són ficticis.

## El model

És una regressió logística entrenada amb PRO-ACT, una base de dades d'assajos clínics d'ELA (4.222 pacients).
Fa servir l'escala funcional ALSFRS-R, la capacitat respiratòria (FVC), el pes i com han canviat amb el temps.

| Què prediu a 6 mesos | AUC |
|---|---|
| La PEG arriba primer | 0,86 |
| La VNI arriba primer | 0,77 |
| Quina de les dues arriba abans | 0,85 |

Una AUC de 0,5 és l'atzar i 1 és encertar sempre. S'ha avaluat amb pacients que el model no havia vist.

## Límits

- És un prototip: **ajuda a decidir, però no substitueix el criteri clínic**.
- Els pacients d'assajos clínics no són iguals que els d'una consulta. Cal validar-lo amb dades d'hospitals.
- Les dades de PRO-ACT no són en aquest repositori perquè la llicència no permet compartir-les.

## On és cada cosa

| Carpeta | Contingut |
|---|---|
| `peg-app/` | L'aplicació web |
| `src/ela/` | El model i el tractament de les dades |
| `models/` | El model entrenat que fa servir l'app |
| `scripts/` | Entrenament i avaluació |
| `reports/` | Resultats |
