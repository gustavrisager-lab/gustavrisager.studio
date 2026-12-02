# gustavrisager.studio

Hjemmesiden for Studio Gustav Risager. Én side i ren HTML og CSS, uden JavaScript og uden byggetrin: det, der ligger her, er det, der vises.

## Filer

- `index.html` er hele siden: tekst, lister, kontakt og udseende.
- Skriften er Helvetica Neue, som ligger på Mac og iPhone i forvejen, med Helvetica og Arial som reserve på andre computere. Der er derfor ingen skriftfiler.
- `icon.png`, `favicon.ico` og `apple-touch-icon.png` er ikonet i browserfanen og på telefonens hjemmeskærm: en sort kasse. Siden peger på `icon.png`; `favicon.ico` ligger der til de programmer, der spørger efter den af gammel vane. Skal ikonet skiftes en dag, så giv den nye fil et nyt navn og ret navnet øverst i `index.html`, ellers bliver browserne ved med at vise det gamle.
- `CNAME` fortæller GitHub, at siden hører til gustavrisager.studio.
- `.nojekyll` beder GitHub vise filerne, som de er.

## Sådan retter du teksten

Åbn `index.html` her på GitHub og tryk på blyanten. Teksten står nederst i filen: afsnittene mellem `<p>` og `</p>`, navnene på listerne mellem `<li>` og `</li>`. Tryk på "Commit changes", så er ændringen ude på siden efter cirka et minut.

Afstande og skriftstørrelser står øverst i filen med de samme tal som i Figma-designet (tegnet 1440 bred): skrift 16,8, linjeafstand 22, margin 25.

Retter du første sætning i teksten, så ret også de to linjer med `description` øverst i filen. Det er dem, søgemaskiner og delte links viser.

Cirklen: siden har to lag. Det hvide har teksten og navnet, det sorte har listerne, mail og telefon. Med en mus ser man det sorte lag gennem en cirkel, der følger musen; det styres af det lille script nederst i `index.html`. Uden mus eller uden script kommer det sorte lag efter det hvide.
