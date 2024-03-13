Exemple avec le fichier `DIDAFTA PETIT PAPILLON Master Web 24bit 48Khz_02-01.wav` du `20240106071726` :

## Début

Le 1 se trouve à 0,647s.

![image](https://github.com/Bludwarf/music-diagram-generator/assets/6860189/0e11b378-a052-4f3f-8ed2-bb64da65d566)
![image](https://github.com/Bludwarf/music-diagram-generator/assets/6860189/4a5af496-6fe7-4a00-926e-fe3140374d14)

Il faut donc que le lecteur démarre dès le début du sample, mais qu'on n'affiche la position "1:1:1" que 647ms après le début du sample.

- [ ] Que peut-on afficher quand on est avant le "1:1:1" ?

## Fin

Le sample dure 3m 28,0s. Il finit plus tard que la structure.

## Structure

La structure compte 92 mesures. Elle peut être découpée comme suit :

- Intro : 12m
  - Pattern partie bombarde : 4m
  - Pattern partie bombarde : 4m
  - Pattern partie bombarde : 4m
- 1ère "ligne" : 40m
  - C1 : 8m
    - Pattern C : 4m
    - Pattern C : 4m
  - Section partie bombarde : 8m
    - Pattern partie bombarde : 4m
    - Pattern partie bombarde : 4m
  - C2 : 8m
    - Pattern C : 4m
    - Pattern C : 4m
  - R : 8m
  - Section partie bombarde : 8m
    - Pattern partie bombarde : 4m
    - Pattern partie bombarde : 4m
- 2e "ligne" : 40m
  - C3 : 8m
    - Pattern C : 4m
    - Pattern C : 4m
  - Section partie bombarde : 8m
    - Pattern partie bombarde : 4m
    - Pattern partie bombarde : 4m
  - C4 : 8m
    - Pattern C : 4m
    - Pattern C : 4m
  - R : 8m
  - Section partie bombarde : 8m
    - Pattern partie bombarde : 4m
    - Pattern partie bombarde : 4m

## Tempo

Comme le sample n'est pas calé précisément sur la grille, ce tempo varie constamment durant le morceau.

Le tempo oscille environ entre 105 et 108 BPM.

## Progression

La progression Tone.js :

```typescript
Tone.Transport.progress
```

Elle correspond à l'avancement dans le morceau en pourcentage.

**Attention** : cette durée n'est pas aussi précise que la variable `time` passée en argument des callback.

- [ ] Comment corriger progress avec time ?

Pour avoir cette progression, on doit spécifier les lignes suivantes :

```typescript
Tone.Transport.loopStart = "0:0"
Tone.Transport.loopEnd = sampleDuration.toSeconds()
```

## Position

Les mesures, battements et double-croches sont 0-indexées sur Time.js mais 1-indexées sur Ableton Live.

Exemple : `0:0:0` dans Time.js correspond à `1:1:1` dans Ableton Live (affiché `1`)

Comme le sample n'est pas calé précisément sur la grille, il faut utiliser des indications de synchro (comme les WrapMarkers d'Ableton Live), pour connaître la correspondance entre temps en secondes du sample et position dans le morceau.

