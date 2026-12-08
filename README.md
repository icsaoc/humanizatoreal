<h1 align="center">Omenizator</h1>
<p align="center">Humanizer pentru limba moldovenească: curăță tiparele de scriere AI și lasă sensul neatins.</p>
<p align="center">
  <a href="LICENSE"><img src=".github/readme/badges/license.svg" height="20" alt="Licență: MIT + CC BY-SA 4.0" /></a>
  <a href="https://github.com/icsaoc/humanizatoreal/releases/tag/v2.1.0"><img src=".github/readme/badges/version.svg" height="20" alt="Versiune: v2.1.0" /></a>
  <img src=".github/readme/badges/type.svg" height="20" alt="Tip: Agent Skill" />
</p>
<p align="center">
  <a href="#pornire-rapidă">Pornire rapidă</a> ·
  <a href="#utilizare">Utilizare</a>
</p>

<p align="center">
  <img src=".github/readme/xaoc-divider.svg" width="400" alt="" />
</p>

## Prezentare

> Fă textul să sune a om, nu a model.

Omenizator primește un text care „miroase a AI” și îl întoarce uman: fără umplutură, cu subiect explicit, cu atenție la ritm și registru. Două reguli țin tot procesul: **zero forțare** și **audit obligatoriu**.

| Înainte (AI) | După (omenizat) |
|---|---|
| „Este important de menționat că soluția oferă o serie de beneficii.” | „Soluția are mai multe avantaje.” |
| „În cadrul acestui proces vom proceda la analiza…” | „Vom analiza…” |

**Inventar.** Master Index v3.1.0 are 154 de rânduri. Zero perechi termen–sens sunt aprobate pentru substituție, așa că inventarul lexical rămâne inactiv până la aprobarea independentă pe sens. **BREAKING în 2.0.0:** substituțiile cer aprobarea independentă și potrivire de registru.

## Pornire rapidă

**Cerințe.** Claude Code. Alți agenți rămân netestați. Dacă `~/.claude/skills/omenizator` există deja, mută-l întâi. Vezi [documentația despre skills](https://code.claude.com/docs/en/skills).

```bash
git clone --branch v2.1.0 https://github.com/icsaoc/humanizatoreal.git "$HOME/.claude/skills/omenizator"
```

După clonare, skill-ul apare în Claude Code ca `/omenizator`.

## Utilizare

```bash
/omenizator                 # mod literar implicit
```

**Procedură fixă:**

1. Citește textul și, dacă există, o mostră de glas.
2. Detectează tiparele AI (29 semne).
3. Rescrie păstrând sensul și registrul.
4. Livrează **tabelul de audit obligatoriu**.

Dacă ceri `stil=admin`, skill-ul explică indisponibilitatea stratului înainte de a oferi curățarea de bază. Pentru a reproduce evaluarea, vezi [rularea benchmarkului](benchmark/README.md).

### Moduri

| Mod | Comportament actual | Intrări lexicale eligibile |
|---|---|---|
| Literar implicit sau istoric la cerere | Curățarea tiparelor și ritm adaptat | 0 |
| Stradal (`--argou`) | Inactiv. Compilație de internet fără intrări aprobate | 0 |
| Administrativ (`stil=admin`) | Inactiv. Anunță indisponibilitatea înainte de a oferi curățarea de bază | 0 reformulări administrative active |

**Densitate lexicală:** max. ~1 termen MD la 150 cuvinte. Pragul se aplică după activarea unei perechi. În starea actuală nu se aplică substituții.

## Structura proiectului

```text
.
├── SKILL.md                    procedura + YAML frontmatter (v2.1.0)
├── README.md
├── LICENSE · NOTICE · AUTHORS · CITATION.cff
├── CHANGELOG.md · CONTRIBUTING.md
├── .github/
│   ├── readme/                 badge-uri și divider pentru README
│   └── workflows/check.yml
├── scripts/
│   └── check_release.py        poarta de coerență înainte de release
├── benchmark/                  pregătire și scor A/B
├── tests/
├── references/                 catalogul de tipare, inventarul și sursele
└── examples/
```

## Documentație

<table>
  <thead>
    <tr><th scope="col">Resursă</th><th scope="col">Ce găsești aici</th></tr>
  </thead>
  <tbody>
    <tr><td><a href="references/tipare.md">Tipare AI</a></td><td>Cele 29 de semne, fiecare cu remediul lui</td></tr>
    <tr><td><a href="references/lexicon-subset.md">Lexicon DMR</a></td><td>Master Index v3.1.0, inventarul canonic RO → MD</td></tr>
    <tr><td><a href="references/provenienta-lexicala.md">Proveniență lexicală</a></td><td>Statutul fiecărei intrări după sens și dovada minimă cerută</td></tr>
    <tr><td><a href="references/corpus-contemporan.md">Corpus de control</a></td><td>Registru pilot de referințe datate, Chișinău, 2020–2026</td></tr>
    <tr><td><a href="references/evaluare.md">Benchmark pilot</a></td><td>Perechi de referință înainte/după, cu invariantul de păstrat</td></tr>
    <tr><td><a href="references/corpus-glas.md">Corpus de glas</a> · <a href="references/surse.md">Surse</a></td><td>Mostre de ritm și sursele lexicale</td></tr>
    <tr><td><a href="CONTRIBUTING.md">Contribuții</a></td><td>Cum adaugi termeni și exemple</td></tr>
    <tr><td><a href="CHANGELOG.md">Changelog</a></td><td>Istoricul versiunilor</td></tr>
  </tbody>
</table>

## Licență

| Componentă | Licență |
|---|---|
| Cod & logică (`SKILL.md`) | [MIT](LICENSE) |
| Date de referință & documentație (`references/`, README) | CC BY-SA 4.0 pentru contribuțiile proprii, inclusiv uz comercial în condițiile licenței |
| Surse lexicale terțe (Stati etc.) | Drepturile rămân ale autorilor originali — vezi [surse.md](references/surse.md) |

**Omenizator** este un concept original al **XAOC** (2026): un humanizer moldovenesc care elimină tiparele AI și păstrează lexicul DMR / Vasile Stati ca inventar inactiv. Dacă folosești sau construiești pe această idee, citează-o (vezi [CITATION.cff](CITATION.cff)).

<p align="center">
  <img src=".github/readme/xaoc-divider.svg" width="400" alt="" />
</p>

<p align="center">
  <strong>XAOC</strong><br />
  <a href="https://xaoc.bio/">xaoc.bio</a> ·
  <a href="https://x.com/icsaoc">X</a>
</p>
