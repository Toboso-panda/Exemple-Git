# Pujar un projecte de Unity a GitHub

Aquest repositori s'ha creat com a exemple per mostrar el procés bàsic de pujar un projecte de Unity a GitHub.

## 1. Crear un repositori a GitHub

Crea un repositori nou i deixa'l buit (sense README ni LICENSE).

## 2. Afegir el .gitignore de Unity

A l'arrel del projecte, afegeix el fitxer `.gitignore` oficial de Unity. Això evitarà pujar fitxers temporals i carpetes que Unity genera automàticament.

## 3. Obrir una terminal a la carpeta del projecte

Inicialitza Git:

```bash
git init
```

## 4. Fer el primer commit

Afegim tots els fitxers necessaris:

```bash
git add .
```

Creem el primer commit:

```bash
git commit -m "Primer commit"
```

## 5. Connectar el projecte amb GitHub

```bash
git branch -M main
git remote add origin https://github.com/EL_TEU_USUARI/NOM_REPOSITORI.git
```

## 6. Pujar el projecte

```bash
git push -u origin main
```

Ja tens el projecte a GitHub!

## Quan facis canvis...

El procés habitual serà:

```bash
git add .
git commit -m "Explicació dels canvis"
git push
```

## Recorda

Si has configurat correctament el `.gitignore`, només es pujaran les carpetes importants del projecte:

* Assets
* Packages
* ProjectSettings

Les carpetes temporals com `Library` o `Temp` no s'han de pujar mai.
