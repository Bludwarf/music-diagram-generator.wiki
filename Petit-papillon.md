Exemple avec le fichier `DIDAFTA PETIT PAPILLON Master Web 24bit 48Khz_02-01.wav` du `20240106071726` :

## Début

Le 1 se trouve à 0,647s.

![image](https://github.com/Bludwarf/music-diagram-generator/assets/6860189/0e11b378-a052-4f3f-8ed2-bb64da65d566)
![image](https://github.com/Bludwarf/music-diagram-generator/assets/6860189/4a5af496-6fe7-4a00-926e-fe3140374d14)

Il faut donc que le lecteur démarre dès le début du sample, mais qu'on n'affiche la position "1:1:1" que 647ms après le début du sample.

- [ ] Que peut-on afficher quand on est avant le "1:1:1" ?

## Durée et fin

Le sample dure 3m 28,0s (soit 208s). Il finit plus tard que la structure.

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

La progression [Tone.js](https://tonejs.github.io/) :

```typescript
Tone.Transport.progress
```

Elle correspond à l'avancement dans le morceau en pourcentage.

**Attention** : cette durée n'est pas aussi précise que la variable `time` passée en argument des callback.

- [ ] Comment corriger progress avec time ?

Pour avoir cette progression, on doit spécifier les lignes suivantes :

```typescript
Tone.Transport.loopStart = 0
Tone.Transport.loopEnd = sampleDuration.toSeconds()
```

Pour synchroniser le sample avec le transport :

```typescript
player.sync().start(0)
```

## Position

Les mesures, battements et double-croches sont 0-indexées sur Tone.js mais 1-indexées sur Ableton Live.

Exemple : `0:0:0` dans Tone.js correspond à `1:1:1` dans Ableton Live (affiché `1`)

Comme le sample n'est pas calé précisément sur la grille, il faut utiliser des indications de synchro (comme les WrapMarkers d'Ableton Live), pour connaître la correspondance entre temps en secondes du sample et position dans le morceau.

## WrapMarker

Exemple de WrapMarkers sur ce morceau dans Ableton Live :

```xml
<WarpMarkers>
	<WarpMarker Id="4" SecTime="0" BeatTime="-1.1762159715284715" />
	<WarpMarker Id="7" SecTime="0.647458333333333358" BeatTime="0" />
	<WarpMarker Id="147" SecTime="2.5494791666666665" BeatTime="4" />
	<WarpMarker Id="148" SecTime="4.5332291666666666" BeatTime="8" />
	<WarpMarker Id="149" SecTime="6.4147291666666666" BeatTime="12" />
	<WarpMarker Id="78" SecTime="8.4474583333333335" BeatTime="16" />
	<WarpMarker Id="144" SecTime="195.61702083333333" BeatTime="356.32361076423575" />
	<WarpMarker Id="145" SecTime="197.82550000000001" BeatTime="360.32361076423575" />
	<WarpMarker Id="146" SecTime="197.84312565104167" BeatTime="360.35486076423575" />
</WarpMarkers>
```

On n'a pas toujours de WarpMarker sur la fin du sample. On peut le déduire en fonction de la fin du Clip et de la durée du sample.

![image](https://github.com/Bludwarf/music-diagram-generator/assets/6860189/11ef0b85-b75b-4e49-9e59-c71fa6ec6a3f)

Dans ce morceau la fin se situe à :

- BeatTime : 383,... (95.3.2+)
- SecTime : 208.283 (3:28:273)

Alors que le dernier WarpMarker se situe à :

- BeatTime : 365,... (91.1.2+)
- SecTime : 197.825 (3:17:825)

- [ ] Conversion BeatTime d'Ableton Live en BarsBeatsSixteenth de Tone.js