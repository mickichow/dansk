<p align="center">
  <img src="assets/logo.svg" alt="dansk" width="440">
</p>

<h1 align="center">dansk</h1>
<p align="center"><strong>Natural Danish. The same meaning.</strong><br>
An Agent Skill for editing Danish prose in Codex and Claude.</p>

[Try it](#try-it) · [Install](#install) · [På dansk](#på-dansk) · [Test cases](TEST.md) · [Blind pilot](PILOT.md) · [Credits](#credits)

## Try it

> **Før:** Vi forventer, at løsningen kan reducere ventetiden, men har på nuværende tidspunkt ikke målt på effekten.
>
> **Efter:** Vi forventer, at løsningen kan forkorte ventetiden, men har endnu ikke målt effekten.

**Korrektur, før → efter:** «Hvis Maja kommer sender jeg besked.» → «Hvis Maja kommer, sender jeg besked.»

**Ingen ændring:** «Hej Naja. Har du tid til at åbne salen 10 minutter før på torsdag? Ellers finder jeg en anden.»

Alle tre stammer fra den [blinde AI-pilot](PILOT.md). Den sidste tekst blev bevidst ikke omskrevet.

Use it on an existing Danish email, post or short memo. It fixes phrases that sound translated or needlessly formal, while keeping dates, conditions, uncertainty and the writer's voice. It leaves good writing alone and respects Danish comma conventions. It doesn't translate, fact-check, detect AI authorship or send messages.

## Install

**Codex:** Place the repository contents in `~/.agents/skills/dansk/`, with `SKILL.md` at that folder's root. For a project-only install, use `.agents/skills/dansk/` in that project. In Codex, invoke `$dansk`. See the [OpenAI guide](https://learn.chatgpt.com/docs/build-skills).

**Claude:** Package the folder as a ZIP with `dansk/SKILL.md` inside. Upload it under **Plugins → Add → Upload plugin**, or **Customize → Skills → Create skill → Upload a skill** on the older interface. See the [Claude guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

For a clean local copy or ZIP, from a directory without an existing `dansk` folder:

```sh
git clone https://github.com/mickichow/dansk.git dansk
git -C dansk archive --format=zip --prefix=dansk/ -o ../dansk.zip HEAD
```

A first prompt: **Brug dansk til at gøre denne mail mere naturlig. Behold datoen og forbeholdet.**

## På dansk

**dansk er en redaktør, ikke en oversætter.** Den gør din danske tekst lettere at læse uden at ændre, hvad du mener. Når du beder om kun komma, er det kun kommaerne, der ændrer sig. Og hvis teksten allerede passer til modtageren, får du den tilbage, som den er.

| Fil | Hvad den bruges til |
| --- | --- |
| [SKILL.md](SKILL.md) | Selve redigeringsmetoden |
| [MOENSTRE.md](MOENSTRE.md) | Typiske steder, hvor dansk tekst bliver stiv eller uklar |
| [EKSEMPLER.md](EKSEMPLER.md) | Før og efter, også når teksten bør stå urørt |
| [KORREKTUR.md](KORREKTUR.md) | Nutids-r, sammensatte ord og andre typiske faldgruber |
| [MODTAGERE.md](MODTAGERE.md) | Samme afslag i tre toner, og eksempler på »jo«, »vist«, »nok«, »vel« og »lige« |
| [PILOT.md](PILOT.md) | Alle tekster og svar fra den blinde AI-pilot |
| [KOMMA.md](KOMMA.md) | Dansk komma, med og uden startkomma |
| [AI-ORD.md](AI-ORD.md) | Danske ord og vendinger, der kan lyde AI-prægede i sammenhæng |
| [TEST.md](TEST.md) | 28 fiktive testcases og en plan for blind sammenligning |

**Status:** Denne gren er en v0.4.0-testkandidat. Den stabile version på `main` er v0.3.1. Den første [blinde AI-pilot](PILOT.md) sammenligner dansk v0.3.0 med Humanizer og almindelig AI-redigering. Resultatet er foreløbigt. Menneskelig læsertest og praktisk installation i begge apps er ikke dokumenteret.

## Credits

Maintained by [Micki Chow](https://github.com/mickichow). Danish adaptation of [Humanizer](https://github.com/blader/humanizer) by Siqi Chen. See [UPSTREAM.md](UPSTREAM.md) for what was adapted and the exact source revision, and [LICENSE](LICENSE) for the original MIT notice. This is an independent project.
