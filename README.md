# Réception de chantier · sous-traitant

Page mobile pour que le sous-traitant de Thib'eau dépannage remplisse la fiche de réception sur place : infos chantier, assurances, travaux réalisés, photos avant/après datées, réserves, conditions, signatures, puis envoi du PDF (WhatsApp, mail…).

Pré-remplissage par le lien (après `#`, rien n'est envoyé au serveur) :

```
https://thibeaudepannage-lgtm.github.io/reception-chantier/#ref=2026-0042&nom=DUPONT&prenom=Marie&adresse=12%20rue%20des%20Lilas&cp=45000&ville=Orléans&tel=06%2012%2034%2056%2078&date=2026-12-16&hArr=09:00&prevu=Remplacement%20du%20raccord
```

Paramètres : `ref`, `nom`, `prenom`, `adresse`, `cp`, `ville`, `tel`, `date` (AAAA-MM-JJ), `hArr` (HH:MM), `devis`, `prevu`.

Tout reste sur le téléphone du sous-traitant (aucun serveur). `jspdf.umd.min.js` : jsPDF 2.5.1 (licence MIT).
