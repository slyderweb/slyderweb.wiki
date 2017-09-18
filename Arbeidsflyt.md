# Arbeidsflyt ved bruk av lokale repo og github - "trekant-metoden"

Vi bruker den såkalte *fork and pull*-modellen, der man arbeider på egne forker (under eget brukernavn på github) av hovedrepoet. Man velger om man ønsker å arbeide kun på github eller også på egen maskin (lokalt). Les mer om samarbeidsmodeller [her](https://help.github.com/articles/about-collaborative-development-models/).

Koden går i retning fra origin/master (hovedrepoet, slyderweb/slyderweb:master) til endret kode på lokal maskin som pushes til eget repo. I eget repo opprettes pullrequest som deretter vurderes og tas inn i origin/master. Pull fra origin/master, push til fork/navnet-på-arbeids-grein, pullrequest til origin/master, altså i en trekantet bevegelse av kode.

Ordforklaringer

* Repo: repository/repositorium, mappe der koden ligger
* Grein:


## Oppsett (dersom man arbeider lokalt)

Først må vi definere hvor vi skal hente og hvor vi skal sende koden vår. Disse stedene ligger ikke lokalt - de ligger *remote*, og vi bruker remote-kommandoen. Det er vanlig å kalle hovedrepoet for origin, og vi bruker linken til repoet som vi finner på github. Følgende kode gjelder da: `git remote add [navnet vi gir denne url-en] [url]`

Om vi ønsker legge til slyderweb-master-repoet, har den denne urlen: https://github.com/slyderweb/slyderweb.git
Vi skriver da følgende kode: `git remote add origin https://github.com/slyderweb/slyderweb.git`

Siden vi ønsker å pushe til vårt eget sted på github, må vi finne linken til denne, også. Vi kan kalle vårt eget sted for fork: `git remote add fork [url]`

For å se alle steder man har koblet seg til, bruk `git remote`, og legg til flagget -v for å få med url-en: `git remote -v`
	
## Begynne arbeidet

Først trenger vi en kopi av origin/master slik at vi har noe å jobbe med. Dersom vi ikke hadde lagt til origin/master-origin tidligere, kunne vi brukt kommandoen clone: `git clone [navn] [url]`

Siden vi var så lure å legge til remote-repoer, er det enkelt å hente ned nyeste versjon med en pull-kommando.Pull gjør to ting, den henter koden (fetch) og forsøker å merge (sammenflette). Ved konflikter er det ingen kode som overskrives, men man må manuelt inn og rydde opp i forviklingene. Siden vi ga hovedrepoet navnet origin, bruker vi følgende kommando: `git pull origin`

Når vi skal gjøre endringer (=JOBBE), så jobber vi på en egen grein for akkurat det vi holder på med der og da. En grein er en versjon av koden som git lagrer på sin måte. Vi skal helst ikke jobbe i mastergreinen, det blir rotete. Når man lager en grein, kopieres den man holder på med (?). Man lager en grein slik: `git branch skriver-ny-funksjon`

Man kan også bytte til den med en gang man lager den slik; -b betyr at man lager en ny grein (branch): `git checkout -b skriver-ny funksjon.`

Man bytter greiner ved å skrive	git checkout [navnet på greinen man vil bytte til]: `git checkout master`
	
Slik blir det lett å prøve ut ulike ting, ved å bare bytte greiner. Ikke bli skremt om alle filene dine forsvinner, det skjer nemlig om du har opprettet en masse filer på en grein og deretter bytter grein. De kommer tilbake ved å bytte tilbake. Hvis du har gått helt i surr og lurer på hvilke greiner du har, er det bare å skrive kommandoen `git branch`. Asteriksen angir hvilken grein du sitter på.


## Underveis i arbeidet

Finne ut hvlike filer som stages (skal følges) og om endringer er skjedd: `git status`

Legg til endrede eller nye filer, denne kommandoen legger til alt, for enkelthetens skyld: `git add -all`

Comitte, husk melding!:	`git commit -m "melding"`

For å se alle committer og evt. merger (sammenfletninger), gjør `git log`

*(?) Ikke helt sikker på hvordan denne virker, ennå*
	`git diff`


## Når man ønsker å dele arbeidet med andre

Siden orgin/master kan ha blitt endret mens vi holdt på med noe annet, må vi hente endringene og flette dem inn i vår kode før fletting (noen har regel om at master alltid skal kunne kjøres = be deployable). Ellers blir det veldig mye arbeid for den som skal vurdere koden (code review) før koden godkjennes inn i master. Bruk `git status`??? for å se hvilke filer dette gjelder, og åpne dem i en tekstbehandler for å fjerne dobbelttekst eller flette endrignene sammen.
	
**Oppdatere fra nyeste master**
Bytt først til lokal mastergrein: `git checkout master`
Hent fra origin/master: `git pull origin master`. Nå vil git forsøke å flette disse to sammen, din lokale master med den nye masteren fra hovedrepoet. Dersom det oppstår konflikter, må dette ryddes opp i før du går videre med masteren.

Man kan også pulle inn til den greinen man jobber i, men da får man muligens en større flettejobb, pluss at man ikke kan skimre endringene i oppdatert master vs den lokale masteren man sitter på. 

Bytt tilbake til arbeidsgreinen: `git checkout skriver-ny-funksjon`. Deretter fletter du mastergreinen inn i arbeidsgreinen:`git merge master`. `git merge` fletter alltid angitt grein inn i nåværende. Etter å ha løst eventuelle konflikter, pusher du til eget repo på github: Push til eget repo på github: `git push fork [navnet på greinen man ønsker å pushe]`
	
## Spørsmål
	
* kunne se endringer mellom lokal master og origin/master før man pull?
	* tror man må bruke git fetch, da