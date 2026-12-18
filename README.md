# Funwithschool
**Learn. Play. Level up.**

Mobiltilpasset læringsportal. MathQuest v2.1 dekker 2.–10. trinn med egne oppgaveverdener, justerbar vanskelighet, 82 trofeer per trinn, dagsmål, prøve, boss, repetisjon og lab.

- `index.html`: hovedportal
- `MathQuest/index.html`: komplett selvstendig HTML-app (ingen eksterne avhengigheter)
- [Live portal](https://langfjurru.github.io/Funwithschool/)
- [MathQuest](https://langfjurru.github.io/Funwithschool/MathQuest/)

## Læreplan
Oppgavebankene er basert på Udirs MAT01-06. Hvert trinn lenker til sine kompetansemål. Oppgavene er egenproduserte øvingsoppgaver; åpne resonnementer, praktisk arbeid og utforskende prosjekter må også øves utenfor automatisk retting.

## Lagring
Fremgang er separat per elev og klassetrinn. Eksisterende v1-profil beholdes på 9. trinn med den gamle nøkkelen `mathquest.v1.profile`; øvrige profiler og trinn bruker `mathquest.v2.*`. Ingen spillerdata sendes til GitHub. Eksport/import gjelder valgt trinn; v1-eksport importeres til 9. trinn. Bruk eksport ved bytte av nettleser/enhet.

## Adventure Mode (v2.1)
Tre animerte eventyr med tre hindringer hver og oppgaver for alle ni klassetrinn: Skattejakten (level 1), Den ødelagte broen (level 3) og Robotfabrikken (level 6). Oppgavene gir XP, engangsbonus og åtte nye trofeer. Fremgang lagres automatisk per elev og trinn. Canvas-animasjoner kjører kun ved riktige svar og respekterer redusert bevegelse. Ingen nye avhengigheter eller lagringsnøkler.
