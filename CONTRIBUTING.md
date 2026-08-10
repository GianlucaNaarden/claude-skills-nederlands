# Bijdragen

Verbeteringen zijn welkom via pull request: typefouten, scherpere instructies, betere voorbeelden, nieuwe skills. Klein houden mag; een PR die een zin verbetert is net zo welkom als een nieuwe skill.

## Eerlijkheidsregels

Elke skill in deze repo houdt zich aan dezelfde regels, en elke bijdrage dus ook:

1. **Geen verzonnen cijfers.** Geen percentages, aantallen of onderzoeksresultaten zonder controleerbare bron. Een skill die Claude leert om cijfers te verzinnen is erger dan geen skill.
2. **Weigeringenblok verplicht.** Elke skill beschrijft expliciet wat hij niet doet of wanneer hij weigert (bijvoorbeeld: geen medische adviezen, geen garanties over resultaat, doorverwijzen bij onderwerpen buiten het vakgebied). Een nieuwe skill zonder zo'n blok wordt niet gemerged.
3. **Nederlands.** De skills zijn Nederlandstalig; dat is het bestaansrecht van deze verzameling. Voorbeelden en context mogen Nederlands zakelijk gebruik weerspiegelen (btw, KvK, AVG enzovoort).
4. **Frontmatter compleet.** Elke SKILL.md heeft minimaal `name` en `description` in de frontmatter, en de mapnaam is gelijk aan de `name`.

## Praktisch

- Een skill per map onder `skills/`, met de `SKILL.md` direct in die map.
- Test je skill eerst zelf in Claude Code of Claude.ai voordat je hem instuurt.
- Beschrijf in de PR kort wat je hebt getest en wat de skill anders maakt dan de bestaande skills.
