# Welcome to the edureteAI wiki!

Pisem ovo kao nacelni vibe check da smo svi na istoj stranici i da su stvari transparentne. Zelja mi je da svatko zna sto se radi i da su bitni taskovi na 2 klika.

# Kanali komunikacije

Ideja: Smanjiti chore komunikaciju na minimum, imati sve sudionike u loopu. Biti max ucinkoviti i max lean. Smanjiti birokraciju i hijerarhiju (kojih nazalost mora biti jer u protivnom su svi izgubljeni) i biti agilan (koliko god ne volim tu metodologiju jer se bastardizira iako je u sasvim ok u svojoj srzi).

## Whatsapp grupa: 

Sluzi za brzu i hitnu komunikaciju jer vidimo da whatsapp nije skalabilan, cim imamo 2 threada misli ja se gubim. Cilj je tu imati sto manje komunikacije, a dok je ima nek bude u glavu. DMs nisu pozeljni jer barem meni tu je stalno kaos. Naravno to sve pada u vodu ako je nekaj zaista hitno.

## Discord: 

Centralno mjesto za discovery/discussion/idea dump. Sve prolazi, u buducnosti se mogu otvoriti vise kanala (news, announcements, development, memes...), u buducnosti ce se svakako prebaciti server u community pa se dobije vise mogucnosti, tipa kanal koji je forum (sa topicima, filterima tipa ovo https://discord.com/channels/714501525455634453/1006460192738783282). Zasad je ovako kako jest dovoljno. Sugeriram koristenje tredova, DMs su pozeljni. Ideja je da tu diskutiramo sve, onda tu ideje umiru ili se formiraju u taskove/issue. 

## Github - https://github.com/snsa-kscc/edureteAI:

Bez brige, nikog ne prisiljavam na logiranje, lol. Ovo je centralni project management tool i mjesto gdje se nalazi kodbaza. Kodbaza je public, sto znaci da svatko moze doprinositi kodu. To se radi kroz pull requeste gdje vi forkate ovaj repo, napravite promjenu i posaljete meni da ja to vidim i ubacim. Normalno, za to trebate imati neko znanje i volju, to ja samo kazem da postoji ta mogucnost i meni je sasvim ok. 

### Github issues - https://github.com/snsa-kscc/edureteAI/issues:

Ovdje ja sebi pisem taskove koje trebam napraviti. U nacelu to je posao PMa (projekt managera), role koju sad hendla Katarina. U buducnosti tu mogu biti bilo kakve stvari, ne samo vezane za development. Biti ce posla oko marketinga. Ideja je tu popisati sve discussione koje smo definirali u taskove i koji ce se trebati odraditi. Tu mozemo staviti filtere, asajnati task odredjenoj osobi. Issue moze otvoriti bilo tko jer je projekt javni, obicno nakon neke diskusije koja se pretvorila u task. 

### Github Projects - https://github.com/users/snsa-kscc/projects/1:

Taskovi tu idu na ovaj [kanban](https://en.wikipedia.org/wiki/Kanban) board i logicno idu iz backloga u ready, pa u progress pa u review pa u done kak se naprave. Nema neke mudrosti. Da ovo editirate, vam ja moram dat rolu. Ako hocete, sibnite github username. 

Prakticno to izgleda ovako. Dogovorimo se da se radi refactor system prompta, uglavimo sve na Discordu, Katarina meni otvara task i stavlja mi u backlog il ready, ovisno kolko je hitno (backlog je manje hitno od ready), kad mi dodje na red, stavljam si da je in progress, kad zavrsim prebacim ga npr. Nini na review, ona pogleda i verificira da je ok i sutne ga u done. I to je u kratkim crtama projektni management softverskih firmi. 

Budete primijetili da postoje i Github Discussions koje su iste ko i forum kanali kod Discorda tak da je moja preporuka da to ne koristimo jer je overkill. 

### Github Wiki

To je ovo. Zgodno za announcements jer ne treba bit logiran za procitati. 

***
***

# Nomenklatura aka glosarij

![Untitled-2025-02-21-0213](https://github.com/user-attachments/assets/fbf03d2a-3f34-4347-8889-d69dc48f0e4d)

LLMovi su stateless, sto znaci da prime tvoj komad teksta i odgovore i zaborave na tebe. Privid memorije je u tome sto svakim novim promptom/inputom ti saljes cjelokupnu komunikaciju koja je bila napravljena s LLMom u tom prozoru. To je moguce jer LLMovi imaju velik context window, odnosno broj tokena koji mogu primiti. Token je najmanja jedinica funkcioniranja LLMova. Opet se referenciram na Karpathyjev [video](https://www.youtube.com/watch?v=7xTGNNLPyMI) gdje je on super objasnio jer je sensei. 

* vision model/multimodalan model - onaj koji uz tekst prima i sliku
* thinking/reasoning model - onaj koji upotrebljava chain of thought, odnosno [system 2](https://thedecisionlab.com/reference-guide/philosophy/system-1-and-system-2-thinking) thinking za razliku od chat modela - [vise ovdje](https://www.youtube.com/watch?v=8-rEFXgMSTk)
* markdown - LLM izbacuje van vama iskljucivo [unicode karaktere](https://en.wikipedia.org/wiki/List_of_Unicode_characters), no odredjena kombinacija unicode karaktera triga [LaTeX](https://en.wikipedia.org/wiki/LaTeX) _parser_ koji onda lijepo oblikuje matematicku notaciju. Da jos malo zakompliciram stvar, edurete app koristi poseban flavor LaTeXa koji se zove [KaTeX](https://katex.org/) koji, you guessed it, ima svoju posebnu kombinaciju karaktera koja triga parser. Ideja je dakle bila hvatati latex kombinaciju unicode karaktera, prebaciti ih da budu katex friendly i onda tek katex _parser_ hvata tu kombu i lijepo je formatira. Preporucam [ovaj](https://www.youtube.com/watch?v=_PPWWRV6gbA) video i [ovaj](https://www.youtube.com/watch?v=sGGddLsrKpE) da skontate o cemu se radi. 

# Prijavljivanje gresaka

Tagajte me u discord, a moze i DM. Dajte samo molim vas prije pogledajte status APIja.

* https://status.openai.com/
* https://status.anthropic.com/
* https://status.fireworks.ai/
* https://status.together.ai/
* https://status.cloud.google.com/ - lupite `ctrl/cmd + f` i nadjite `gemini` i valjda je to to. Mislim, to je google, ni oni sami ne znaju jel im ista radi ili ne.

Ovo je prvi draft, nadopunjavam kako se sjetim i kad bude potrebno.

