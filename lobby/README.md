# Ovečky do Betléma – varianta s kódem hry

Stejná hra jako v kořeni repozitáře, ale **bez pevného klíče a pevného ID televize**. Každá televize si při spuštění vygeneruje čtyřmístný kód, ukáže ho nahoře na obrazovce a mobil ho opíše. Kód určuje, ke které hře se mobil připojí, takže může běžet libovolně mnoho her naráz (každá televize jedna, vždy se čtyřmi hráči).

Původní nasazení v kořeni (pevné ID, klíč, QR vytištěný jednou) zůstává beze změny.

## Nasazení
Složka `lobby/` v repozitáři s GitHub Pages: `index.html` (televize), `hrac.html` (mobil), `tisk.html` (QR k vytištění). Adresa je `…/lobby/`.

## Jak se hraje
1. Na televizi otevři `…/lobby/index.html` (klávesa F = celá obrazovka). Nahoře je kód hry, třeba **4821**.
2. Mobil naskenuje QR kód z `tisk.html` (vede na `hrac.html`) a opíše kód. Kód jde dát i do adresy: `hrac.html#4821`.
3. Až jsou všichni „připraveni“, kolo začne. Volné pastýře vede počítač.

QR kód je jeden pro všechny televize, protože kód se opisuje. Vytiskni ho z `tisk.html` otevřeného z adresy na GitHub Pages.

## Co hlídá, aby se hry nepletly
- Kód si televize zabere u zprostředkovatele PeerJS jako ID `betlem-l<kód>`. Když ho už drží jiná hra, vezme si nový kód. Dvě hry nikdy nemají stejný.
- Mobil, který opíše neexistující kód, se po pár sekundách vrátí na zadání a napíše to.
- „Změnit kód“ dole na mobilu (mimo kolo) vrátí na zadání. Po obnovení stránky se mobil připojí ke stejné hře.
- Po skončení hry nebo změně kódu se mobil po několika pokusech sám vrátí na zadání kódu.

## Omezení
- Kdo uhodne nebo uvidí kód, může se k hře připojit. Je to hra na výloze, ne uzavřená místnost. Hra pojme čtyři hráče, další čekají.
- Čtyřmístný kód dává 9 000 možností. Pro desítky her naráz stačí, kolize řeší zabrání ID.
- Spojení jde přímo (WebRTC), a když to síť nedovolí, přes veřejné servery MQTT (viz README v kořeni).

## Volby v adrese (televize)
`?cas=120` délka kola, `?snih` zasněžená paleta, `?zvuk` zvuk i z televize, `?bezvlku`, `?necinnost=90` s do odpojení nečinného hráče, `?ladit` ladicí výpisy.
