<!--
author:   Günter Dannoritzer
email:    g.dannoritzer@wvs-ffm.de
version:  1.4
date:     16.12.2026
language: de
narrator: Deutsch Female

language: de
comment: RSA – Lernfeld 11b, Fachinformatiker Systemintegration, 3. Ausbildungsjahr

@teiler: <span style="display:inline-block; min-width:2.4em; padding:0.4em; margin:0.15em; text-align:center; border-radius:6px; background-color:#e5e7eb; color:#374151; font-weight:bold;">@0</span>

@teiler.ok: <span style="display:inline-block; min-width:2.4em; padding:0.4em; margin:0.15em; text-align:center; border-radius:6px; background-color:#dcfce7; color:#15803d; font-weight:bold;">@0</span>

@teiler.no: <span style="display:inline-block; min-width:2.4em; padding:0.4em; margin:0.15em; text-align:center; border-radius:6px; background-color:#fee2e2; color:#b91c1c; font-weight:bold;">@0</span>

icon:    https://raw.githubusercontent.com/dsp77/wvs-liascript/0938e2e0ce751e270e3e36b8ecfeb09044a41aa0/wvs-logo.png

tags:     LiaScript, RSA, Verschlüsselung, Kryptographie

link:     https://cdn.jsdelivr.net/chartist.js/latest/chartist.min.css

script:   https://cdn.jsdelivr.net/chartist.js/latest/chartist.min.js

attribute: Lizenz: [CC BY-SA](https://creativecommons.org/licenses/by-sa/4.0/)

-->

# RSA – asymmetrische Verschlüsselung

**LF11b | Fachinformatiker Systemintegration | Vorbereitung auf die APT2**

Bearbeitungszeit: ca. 135 Minuten (bei guten Vorkenntnissen 90 Minuten).

Diese Einheit enthält folgenden Lernpfad:

![Lernpfad RSA](./02_img/lf11-rsa-lernpfad.svg)


Rechnen Sie zunächst auf Papier. Nutzen Sie die Eingabefelder anschließend zur Selbstkontrolle. Ein einfacher Taschenrechner ist hilfreich.

## Handlungssituation

Alice möchte Bob eine vertrauliche Nachricht über ein unsicheres Netzwerk senden. Beide haben vorher keinen gemeinsamen geheimen Schlüssel vereinbart. Bob erzeugt deshalb ein Schlüsselpaar. Alice erhält seinen öffentlichen Schlüssel und verschlüsselt damit ihre Nachricht. Bob entschlüsselt sie mit seinem privaten Schlüssel. Eve hört die Kommunikation ab.

![Alice-Bob und Eve](./02_img/lf11-rsa-alice-bob-eve.svg)

Voraussetzung ist, dass Alice tatsächlich Bobs öffentlichen Schlüssel erhält und nicht einen von Eve ausgetauschten Schlüssel. Die Authentizität von Schlüsseln ist eine eigene Sicherheitsaufgabe.

## Lernpfad

| Station | Leitfrage |
|---|---|
| 1 – Grundlagen | Was sind Primzahlen, Modulo und Teilerfremdheit? |
| 2 – Schlüssel | Wie entstehen öffentlicher und privater Schlüssel? |
| 3 – Verschlüsselung | Wie wird aus Klartext ein Geheimtext? |
| 4 – Entschlüsselung | Wie rechnen wir mit großen Potenzen? |
| 5 – Angriff | Wie lässt sich ein kleiner RSA-Schlüssel rekonstruieren? |
| 6 – Transfer | Warum braucht echtes RSA zusätzliche Sicherheitsmaßnahmen? |

## Primzahlen und Faktorisierung

Eine Primzahl ist eine natürliche Zahl größer als 1, die genau zwei positive Teiler besitzt: 1 und sich selbst. Beispiele sind 2, 3, 5, 7, 11 und 17. Die Zahl 1 ist keine Primzahl.

Zwei Primzahlen zu multiplizieren ist einfach: $11\cdot17=187$. Die Umkehrung ist die Primfaktorzerlegung (Faktorisierung): Aus 187 sollen die Faktoren 11 und 17 gefunden werden. Dazu kann man kleine Primzahlen als mögliche Teiler testen. Bei sehr großen, geeignet gewählten Primzahlen ist die Umkehrung mit bekannten klassischen Verfahren sehr aufwendig.

### Übung: Primzahlen erkennen und Produkte zerlegen

**Teil A – Primzahlen finden**

Welche der folgenden Zahlen sind Primzahlen? Markieren Sie alle richtigen Antworten.

[[ ]] 1
[[X]] 2
[[X]] 3
[[ ]] 4
[[X]] 5
[[X]] 7
[[ ]] 9
[[X]] 11
[[X]] 13
[[ ]] 15
[[X]] 17
[[ ]] 21
************
Eine Primzahl ist größer als 1 und besitzt genau zwei positive Teiler. Damit sind 2, 3, 5, 7, 11, 13 und 17 Primzahlen.
************

**Teil B – Primfaktorzerlegung**

Zerlegen Sie jedes Produkt in **zwei Primzahlen aus der eben gefundenen Liste**. Tragen Sie den kleineren Primfaktor in das erste Feld ein.

$$21 = p\cdot q$$

[[3]] $\cdot$ [[7]]

$$33 = p\cdot q$$

[[3]] $\cdot$ [[11]]

$$65 = p\cdot q$$

[[5]] $\cdot$ [[13]]

$$77 = p\cdot q$$

[[7]] $\cdot$ [[11]]

$$91 = p\cdot q$$

[[7]] $\cdot$ [[13]]

$$187 = p\cdot q$$

[[11]] $\cdot$ [[17]]

<details>
<summary>Hinweis anzeigen</summary>

Testen Sie die gefundenen Primzahlen als mögliche Teiler. Wenn die Division keinen Rest ergibt, ist der zweite Faktor der Quotient.

</details>

<details>
<summary>Musterlösung anzeigen</summary>

$21=3\cdot7$, $33=3\cdot11$, $65=5\cdot13$, $77=7\cdot11$, $91=7\cdot13$ und $187=11\cdot17$.

</details>

> **Bezug zu RSA:** Bei RSA werden zwei Primzahlen $p$ und $q$ multipliziert. Der öffentliche Modul $n=p\cdot q$ darf bekannt sein. Die Zerlegung eines sehr großen Moduls zurück in $p$ und $q$ soll dagegen praktisch nicht durchführbar sein.

## Modulo – Rechnen mit Resten

Modulo liefert den ganzzahligen Rest einer Division. 17 geteilt durch 5 ergibt 3 mit Rest 2. 

![Modulo Operation 17%5](./02_img/lf11-rsa-modulo.svg)

Daher gilt:

$$17=3\cdot5+2$$

$$17\bmod5=2$$

Der Rest liegt bei einem positiven Divisor $n$ immer zwischen 0 und $n-1$. Bei RSA begrenzt diese Operation die Ergebnisse, selbst wenn sehr große Potenzen auftreten.

**Experiment:** Verändern Sie die Zahlen im Rechner.

<div id="rsa-modulo"></div>
<script>
(function(){
 const root=document.getElementById('rsa-modulo');
 if(!root) return;
 root.innerHTML='<label>Zahl a: <input type="number" min="0" max="1000000" value="17"></label> <label>Divisor b: <input type="number" min="1" max="1000000" value="5"></label><p role="status"></p>';
 const [a,b]=root.querySelectorAll('input');
 const out=root.querySelector('p');
 function update(){const x=a.valueAsNumber,y=b.valueAsNumber;out.textContent=Number.isInteger(x)&&Number.isInteger(y)&&x>=0&&x<=1000000&&y>=1&&y<=1000000?`${x} = ${Math.floor(x/y)} · ${y} + ${x%y}; Rest: ${x%y}`:'Bitte gültige ganze Zahlen eingeben.';}
 a.oninput=b.oninput=update;update();
})();
</script>

### Was bedeutet teilerfremd?

Zwei Zahlen sind **teilerfremd**, wenn es außer der Zahl 1
keine Zahl gibt, durch die beide Zahlen ohne Rest geteilt
werden können.

Um das herauszufinden, betrachten wir zunächst alle
Teiler einer Zahl.

Ein **Teiler** ist eine Zahl, durch die eine andere
Zahl ohne Rest geteilt werden kann.

Die Zahl 6 besitzt beispielsweise folgende Teiler:

@teiler(1) @teiler(2) @teiler(3) @teiler(6)

Denn es gilt:

$$
\begin{aligned}
6 : 1 &= 6 \\
6 : 2 &= 3 \\
6 : 3 &= 2 \\
6 : 6 &= 1
\end{aligned}
$$

Bei keiner dieser Divisionen bleibt ein Rest übrig.

Die Zahl 4 ist dagegen kein Teiler von 6, da bei
der Division ein Rest übrig bleibt:

$$
6 \bmod 4 = 2
$$

#### Beispiel 1: Sind 5 und 6 teilerfremd?

Wir schreiben zunächst alle Teiler der beiden Zahlen auf.

| Zahl | Teiler |
| :--- | :--- |
| 5 | @teiler.ok(1) @teiler(5) |
| 6 | @teiler.ok(1) @teiler(2) @teiler(3) @teiler(6) |

Die einzige Zahl, die in beiden Zeilen vorkommt,
ist die Zahl 1.

Es gibt also außer der 1 keine Zahl, durch die
sowohl 5 als auch 6 ohne Rest geteilt werden können.

> **Ergebnis:** Die Zahlen 5 und 6 sind teilerfremd.

#### Beispiel 2: Sind 4 und 6 teilerfremd?

Auch hier schreiben wir zunächst alle Teiler auf.

| Zahl | Teiler |
| :--- | :--- |
| 4 | @teiler.ok(1) @teiler.no(2) @teiler(4) |
| 6 | @teiler.ok(1) @teiler.no(2) @teiler(3) @teiler(6) |

In beiden Zeilen kommen die Zahlen 1 und 2 vor.

Die Zahlen 4 und 6 lassen sich also nicht nur
durch 1, sondern auch durch 2 ohne Rest teilen.

$$
\begin{aligned}
4 : 2 &= 2 \\
6 : 2 &= 3
\end{aligned}
$$

Sie besitzen damit einen weiteren gemeinsamen
Teiler außer der Zahl 1.

> **Ergebnis:** Die Zahlen 4 und 6 sind nicht teilerfremd.

#### Beispiel 3: Sind 1 und 6 teilerfremd?

| Zahl | Teiler |
| :--- | :--- |
| 1 | @teiler.ok(1) |
| 6 | @teiler.ok(1) @teiler(2) @teiler(3) @teiler(6) |

Die Zahl 1 besitzt nur einen einzigen Teiler:
die Zahl 1 selbst.

Deshalb kann sie mit der Zahl 6 auch nur
den Teiler 1 gemeinsam haben.

> **Ergebnis:** Die Zahlen 1 und 6 sind teilerfremd.

Die Zahl 1 ist zu jeder positiven ganzen Zahl
teilerfremd.

## Die eulersche Phi-Funktion (Teilerfremdenfunktion)

Die **eulersche Phi-Funktion** wird mit $\varphi(n)$ bezeichnet. Sie zählt, wie viele positive ganze Zahlen **kleiner als $n$** zu $n$ **teilerfremd** sind.

$$
\varphi(n)=\left|\left\{a\in\mathbb{N}\mid 1\leq a<n\;\text{ und }\;\operatorname{ggT}(a,n)=1\right\}\right|
$$

Einfach gesagt gehen wir so vor:

1. Wir betrachten alle Zahlen von 1 bis $n-1$.
2. Wir prüfen bei jeder Zahl, ob ihr größter gemeinsamer Teiler mit $n$ gleich 1 ist.
3. Wir zählen alle Zahlen, für die das gilt.

### Beispiel: Welche Zahlen sind zu 6 teilerfremd?

Wir untersuchen nun alle positiven ganzen Zahlen,
die kleiner als 6 sind.

| Zahl | Teiler der Zahl | Gemeinsame Teiler mit 6 | Teilerfremd? |
| :---: | :--- | :--- | :---: |
| 1 | @teiler.ok(1) | 1 | Ja |
| 2 | @teiler.ok(1) @teiler.no(2) | 1, 2 | Nein |
| 3 | @teiler.ok(1) @teiler.no(3) | 1, 3 | Nein |
| 4 | @teiler.ok(1) @teiler.no(2) @teiler(4) | 1, 2 | Nein |
| 5 | @teiler.ok(1) @teiler(5) | 1 | Ja |

**Farblegende:**

@teiler.ok(1) Gemeinsamer Teiler 1

@teiler.no(2) Weiterer gemeinsamer Teiler

@teiler(4) Nicht gemeinsamer Teiler

Von den fünf untersuchten Zahlen sind also
genau zwei zu 6 teilerfremd: die Zahlen 1 und 5.

Diese Anzahl benötigen wir später bei der
Berechnung der eulerschen Phi-Funktion.

$$
\varphi(6)=2
$$

### Der größte gemeinsame Teiler (ggT)

Der größte gemeinsame Teiler zweier Zahlen ist
die größte Zahl, durch die beide Zahlen ohne
Rest geteilt werden können.

Für die Zahlen 4 und 6 haben wir bereits die
gemeinsamen Teiler 1 und 2 ermittelt.

Der größte gemeinsame Teiler ist also 2.

$$
\operatorname{ggT}(4,6)=2
$$

Bei den Zahlen 5 und 6 ist die Zahl 1 der
einzige gemeinsame Teiler.

$$
\operatorname{ggT}(5,6)=1
$$

Daraus ergibt sich eine einfache mathematische
Regel zur Überprüfung der Teilerfremdheit:

> **Merksatz:** Zwei Zahlen sind genau dann
> teilerfremd, wenn ihr größter gemeinsamer
> Teiler gleich 1 ist.

$$
\operatorname{ggT}(a,b)=1
$$

**Achtung:** Teilerfremde Zahlen müssen selbst
keine Primzahlen sein.

Beispielsweise sind auch die Zahlen 8 und 9
teilerfremd, obwohl beide keine Primzahlen sind.

| Zahl | Teiler |
| :--- | :--- |
| 8 | @teiler.ok(1) @teiler(2) @teiler(4) @teiler(8) |
| 9 | @teiler.ok(1) @teiler(3) @teiler(9) |

$$
\operatorname{ggT}(8,9)=1
$$

### Übung: Teilerfremdheit und Phi-Funktion

Welche der folgenden Zahlen sind zu 12 teilerfremd?

- [[X]] 1
- [[ ]] 2
- [[ ]] 3
- [[ ]] 4
- [[X]] 5
- [[ ]] 6
- [[X]] 7
- [[ ]] 8
- [[ ]] 9
- [[ ]] 10
- [[X]] 11
************

Die Zahl 12 besitzt die folgenden Teiler:

@teiler(1) @teiler(2) @teiler(3) @teiler(4)
@teiler(6) @teiler(12)

Nur die Zahlen 1, 5, 7 und 11 besitzen
mit der Zahl 12 keinen weiteren gemeinsamen
Teiler außer der Zahl 1.

Daher gilt:

$$
\varphi(12)=4
$$

************

**Bestimmen Sie den größten gemeinsamen Teiler
von 8 und 12.**

[[4]]
[[?]] Schreiben Sie zunächst alle Teiler
der beiden Zahlen auf.

**Bestimmen Sie den größten gemeinsamen Teiler
von 9 und 14.**

[[1]]

**Sind die Zahlen 9 und 14 teilerfremd?**

- [(X)] Ja
- [( )] Nein

### Bedeutung der Teilerfremdheit für RSA

Bei RSA benötigen wir die Teilerfremdheit
an zwei Stellen:

1. Bei der eulerschen Phi-Funktion bestimmen
   wir die Anzahl der zu $n$ teilerfremden
   positiven ganzen Zahlen kleiner als $n$.

2. Bei der Auswahl des öffentlichen Exponenten
   $e$ müssen wir sicherstellen, dass dieser
   zu $\varphi(n)$ teilerfremd ist.

   $$
   \operatorname{ggT}(e,\varphi(n))=1
   $$

Nur wenn diese Bedingung erfüllt ist, können
wir das benötigte multiplikative Inverse und
damit den privaten Exponenten $d$ berechnen.


## RSA – Überblick

Bob erzeugt zwei zusammengehörige Schlüssel. Beide enthalten dasselbe RSA-Modul $n$, aber unterschiedliche Exponenten $e$ und $d$ (die Exponenten können in Sonderfällen auch gleich sein).

![RSA Schlüsselerzeugung](./02_img/lf11-rsa-key-generation.svg)

Wir verwenden durchgehend das vereinfachte Beispiel $p=3$, $q=11$. Dieses sogenannte Toy-RSA ist nicht für echte vertrauliche Daten geeignet.

## Schritt 1 – Primzahlen wählen

Bob wählt zwei unterschiedliche Primzahlen: $p=3$ und $q=11$. In der Praxis werden große, zufällige Primzahlen mit geeigneten kryptografischen Verfahren erzeugt. Die beiden Faktoren bleiben geheim, denn wer sie kennt, kann den privaten Schlüssel rekonstruieren.

## Schritt 2 – RSA-Modul berechnen

Bob multipliziert beide Primzahlen:

$$n=p\cdot q=3\cdot11=33$$

Das RSA-Modul ist die gemeinsame Rechengrundlage beider Schlüssel. Klartext und Geheimtext werden in unserem Modell als ganze Zahlen zwischen 0 und 32 dargestellt. Das Modul darf veröffentlicht werden, die Faktoren nicht.

## Schritt 3 – Phi-Funktion berechnen

Die eulersche Phi-Funktion zählt, wie viele positive ganze Zahlen kleiner als $n$ zu $n$ teilerfremd sind. Bei 6 sind das nur 1 und 5, also $\varphi(6)=2$.

![Teilerfremd](./02_img/lf11-rsa-teilerfremd.png)

Bei einem Produkt zweier unterschiedlicher Primzahlen gilt:

$$\varphi(n)=(p-1)(q-1)$$

Warum? Unter den Zahlen 1 bis $pq$ sind genau $q$ Vielfache von $p$ und $p$ Vielfache von $q$. Das einzige gemeinsame Vielfache in diesem Bereich ist $pq$ selbst. Somit bleiben $pq-q-p+1=(p-1)(q-1)$ teilerfremde Zahlen übrig.

Für Bob:

$$\varphi(33)=(3-1)(11-1)=2\cdot10=20$$

Diese Zahl benötigen wir, um die Exponenten aufeinander abzustimmen. Sie wird nicht veröffentlicht.

## Schritt 4 – Öffentlichen Exponenten wählen

Der Exponent $e$ wird später beim Verschlüsseln als Hochzahl verwendet. Für unser Verfahren wählen wir ihn so, dass $1<e<\varphi(n)$ und $\operatorname{ggT}(e,\varphi(n))=1$ gelten. Nur bei Teilerfremdheit existiert ein multiplikatives Inverses modulo $\varphi(n)$.

| Kandidat e | ggT mit 20 | Geeignet? |
|---:|---:|---|
| 2 | 2 | Nein |
| 3 | 1 | Ja |
| 5 | 5 | Nein |
| 7 | 1 | Ja |

Bob entscheidet sich für $e=3$. Damit steht der öffentliche Schlüssel $(33,3)$ fest.

Ist 9 als Exponent bei Phi = 20 geeignet?

[(X)] Ja, der ggT ist 1.
[( )] Nein, 9 ist keine Primzahl.
[( )] Nein, 9 ist größer als 3.

## Schritt 5 – Privaten Exponenten bestimmen

Der private Exponent $d$ soll die Verschlüsselung rückgängig machen. Dazu muss er folgende Bedingung erfüllen:

$$e\cdot d\bmod\varphi(n)=1$$

Man nennt $d$ das multiplikative Inverse von $e$ modulo $\varphi(n)$. Es ist nicht der gewöhnliche Kehrwert $1/e$.

Einsetzen ergibt $3d\bmod20=1$. Wir suchen ein Vielfaches von 3, das genau um 1 größer als ein Vielfaches von 20 ist.

$$3d=1+k\cdot20$$

$$d=\frac{1+k\cdot20}{3}$$

| k | Zähler | Ergebnis |
|---:|---:|---|
| 0 | 1 | nicht ganzzahlig |
| 1 | 21 | 7 |

Probe: $3\cdot7=21$ und $21\bmod20=1$. Also ist $d=7$. Wir wählen den kleinsten positiven Vertreter. Bei großen Zahlen wird das Inverse effizienter mit dem erweiterten euklidischen Algorithmus berechnet.

<div id="rsa-inverse"></div>
<script>
(function(){const root=document.getElementById('rsa-inverse');if(!root)return;root.innerHTML='<label>Teste d (1–19): <input type="range" min="1" max="19" value="1"></label><p role="status"></p>';const input=root.querySelector('input'),out=root.querySelector('p');function update(){const d=Number(input.value),r=3*d%20;out.textContent=`d = ${d}: 3 · ${d} = ${3*d}; Rest modulo 20 = ${r}. ${r===1?'Passendes d gefunden!':'Gesucht ist Rest 1.'}`;}input.oninput=update;update();})();
</script>

## Das Schlüsselpaar

| Größe | Wert | Sichtbarkeit |
|---|---:|---|
| p | 3 | geheim |
| q | 11 | geheim |
| n | 33 | öffentlich |
| Phi | 20 | geheim |
| e | 3 | öffentlich |
| d | 7 | geheim |

**Public Key: (33, 3)** – Alice darf ihn kennen.

**Private Key: (33, 7)** – Bob hält ihn geheim. Reale private Schlüssel enthalten häufig weitere Parameter.

## Verschlüsseln

Alice möchte die Zahl $m=4$ senden. $m$ steht für Message (Klartext), $c$ für Ciphertext (Geheimtext). Die Nachricht muss im Bereich $0\leq m<n$ liegen. In echten Anwendungen werden Daten zunächst geeignet kodiert und mit Padding versehen.

Alice verwendet Bobs öffentlichen Schlüssel $(n,e)=(33,3)$:

$$c=m^e\bmod n$$

1. Werte einsetzen: $c=4^3\bmod33$.
2. Potenz berechnen: $4^3=4\cdot4\cdot4=64$.
3. Rest bestimmen: $64=1\cdot33+31$.

Alice sendet den Geheimtext $c=31$.

## Entschlüsseln – das Problem großer Potenzen

Bob empfängt 31 und verwendet seinen privaten Schlüssel $(33,7)$:

$$m=c^d\bmod n=31^7\bmod33$$

Schon $31^7=27\,512\,614\,111$ ist unhandlich. Wir können aber nach jeder Multiplikation den Rest bilden, ohne das Endergebnis zu verändern:

$$(a\cdot b)\bmod n=((a\bmod n)\cdot(b\bmod n))\bmod n$$

Beispiel: $12\cdot13\bmod5=156\bmod5=1$. Alternativ: $2\cdot3\bmod5=1$. Beide Wege ergeben denselben Rest.

## Square-and-Multiply – wiederholtes Quadrieren

Wir berechnen zunächst Potenzen mit Exponenten 1, 2, 4, 8 usw. Jede entsteht durch Quadrieren der vorherigen Potenz. Nach jedem Schritt bilden wir den Rest.

| Potenz | Rechnung | Rest modulo 33 |
|---|---|---:|
| $31^1$ | $31$ | 31 |
| $31^2$ | $31\cdot31=961$ | 4 |
| $31^4$ | $4\cdot4=16$ | 16 |

Da $7=4+2+1$, gilt $31^7=31^4\cdot31^2\cdot31^1$. Wir multiplizieren die entsprechenden Reste:

$$16\cdot4\bmod33=31$$

$$31\cdot31\bmod33=4$$

Bob erhält wieder $m=4$. Bei größeren Exponenten wird genauso verfahren: Beispielsweise ist $27=16+8+2+1$.

Warum funktioniert RSA? Die Exponenten erfüllen $ed=1+k\varphi(n)$. Zusammen mit der Konstruktion des Moduls garantiert dies, dass die beiden Potenzierungen einander rückgängig machen. Ein formaler Beweis ist hier nicht erforderlich.

## Aufgabe 1 – Mathematische Grundlagen

Berechnen Sie auf Papier und überprüfen Sie anschließend Ihre Ergebnisse.

$17\bmod5$:

[[2]]

$42\bmod11$:

[[9]]

$64\bmod33$:

[[31]]

$\operatorname{ggT}(7,20)$:

[[1]]

$\operatorname{ggT}(6,20)$:

[[2]]

$3^4\bmod11$:

[[4]]

## Aufgabe 2 – Schlüsselpaar erzeugen

Bob wählt $p=5$, $q=11$, $e=3$. Berechnen Sie die folgenden Größen und notieren Sie beide Schlüssel auf Papier.

RSA-Modul $n$:

[[55]]

Phi-Funktion:

[[40]]

Kleinster positiver privater Exponent $d$:

[[27]]
[[?]] Suchen Sie ein k, sodass (1 + k · 40) / 3 ganzzahlig ist.

<details>
<summary>Musterlösung anzeigen</summary>

Public Key: $(55,3)$  
Private Key: $(55,27)$

Probe: $3\cdot27=81=2\cdot40+1$.

</details>

## Aufgabe 3 – Geeignete Exponenten

Für $\varphi(n)=40$: Welche Exponenten sind geeignet? Begründen Sie die Auswahl auf Papier.

[[ ]] 2
[[X]] 3
[[ ]] 5
[[X]] 7
[[X]] 9
[[ ]] 10
[[X]] 11
[[ ]] 20

## Aufgabe 4 – Verschlüsseln

Alice möchte $m=7$ mit Bobs Public Key (55, 3) verschlüsseln. Berechnen Sie den Geheimtext und dokumentieren Sie Ihren Rechenweg.

[[13]]
[[?]] Berechnen Sie 7 hoch 3 und anschließend den Rest modulo 55.

## Aufgabe 5 – Entschlüsseln

Bob empfängt $c=13$. Sein Private Key lautet (55, 27). Berechnen Sie die folgenden Reste durch wiederholtes Quadrieren.

$13^1\bmod55$:

[[13]]

$13^2\bmod55$:

[[4]]

$13^4\bmod55$:

[[16]]

$13^8\bmod55$:

[[36]]

$13^{16}\bmod55$:

[[31]]

Zerlegen Sie 27 in Zweierpotenzen und multiplizieren Sie die passenden Reste. Welcher Klartext ergibt sich?

[[7]]
[[?]] 27 = 16 + 8 + 2 + 1.

## Angriff auf RSA

Eve kennt den öffentlichen Schlüssel und den Geheimtext. Sie kennt aber weder die Primfaktoren noch Phi oder den privaten Exponenten. Bei unserem kleinen Beispiel kann sie $n=33$ faktorisieren: $33=3\cdot11$. Danach berechnet sie Phi = 20 und aus e = 3 den privaten Exponenten d = 7. Mit dem rekonstruierten Schlüssel kann sie den Geheimtext entschlüsseln.

Für die Faktorisierung durch Probeteilung genügt es, Primzahlen bis zur Quadratwurzel des Moduls zu prüfen: Wenn beide Faktoren größer wären, wäre ihr Produkt größer als das Modul.

Die Faktorisierung ist ein möglicher Angriff auf RSA. Die Sicherheit von RSA ist nicht allgemein als mathematisch gleichwertig zur Schwierigkeit der Faktorisierung bewiesen.

## Aufgabe 6 – RSA-Challenge

Sie übernehmen Eves Rolle. Rekonstruieren Sie den privaten Schlüssel aus den öffentlichen Daten. Rechnen Sie auf Papier, tragen Sie Ihre Ergebnisse ein und überprüfen Sie diese. Die Reihenfolge der Primfaktoren ist beliebig. Gesucht ist der kleinste positive inverse Exponent modulo Phi.

<div id="rsa-challenge"></div>
<script>
(function(){
 const root=document.getElementById('rsa-challenge');if(!root)return;
 function gcd(a,b){while(b){[a,b]=[b,a%b];}return a;}
 function inverse(e,phi){for(let d=1;d<phi;d++)if(e*d%phi===1)return d;throw Error('Kein Inverses');}
 function powmod(a,b,n){let r=1;while(b>0){if(b%2===1)r=r*a%n;a=a*a%n;b=Math.floor(b/2);}return r;}
 const pools=[[3,5,7,11,13],[11,13,17,19,23,29],[31,37,41,43,47,53,59,61]];
 function generate(level){const pool=pools[level],pick=a=>a[Math.floor(Math.random()*a.length)];const p=pick(pool),q=pick(pool.filter(x=>x!==p)),n=p*q,phi=(p-1)*(q-1),e=[3,5,7,11,13,17,19,23].find(x=>x<phi&&gcd(x,phi)===1),d=inverse(e,phi);const m=2+Math.floor(Math.random()*(n-2));return {p,q,n,phi,e,d,m,c:powmod(m,e,n)};}
 root.innerHTML=`<div style="border:1px solid #888;border-radius:8px;padding:1em"><label>Schwierigkeit: <select><option value="0">Einfach</option><option value="1" selected>Mittel</option><option value="2">Schwer</option></select></label> <button type="button" data-action="new">Neue Aufgabe</button><p data-info style="font-size:1.2em;font-weight:bold"></p><div data-fields></div><p><button type="button" data-action="check">Überprüfen</button> <button type="button" data-action="hint">Tipp</button> <button type="button" data-action="solution">Lösung</button></p><p data-feedback role="status" style="white-space:pre-line"></p><p data-help style="white-space:pre-line"></p></div>`;
 const fields=root.querySelector('[data-fields]'),info=root.querySelector('[data-info]'),feedback=root.querySelector('[data-feedback]'),help=root.querySelector('[data-help]'),select=root.querySelector('select');
 const labels={p:'Primzahl p',q:'Primzahl q',phi:'Phi-Funktion',d:'Privater Exponent d',m:'Klartext m'};
 for(const [key,label] of Object.entries(labels)){const line=document.createElement('p'),lab=document.createElement('label'),input=document.createElement('input');lab.textContent=label+' ';input.type='number';input.step='1';input.min='0';input.dataset.key=key;input.style.width='8em';lab.append(input);line.append(lab);fields.append(line);}
 let task,hint=0;
 function reset(initial=false){task=initial?{p:11,q:17,n:187,phi:160,e:7,d:23,m:8,c:powmod(8,7,187)}:generate(Number(select.value));info.textContent=`Public Key: (${task.n}, ${task.e}) | Geheimtext: ${task.c}`;fields.querySelectorAll('input').forEach(x=>x.value='');feedback.textContent=help.textContent='';hint=0;}
 function check(){const a={};fields.querySelectorAll('input').forEach(x=>a[x.dataset.key]=x.valueAsNumber);const factors=[task.p,task.q];const ok={p:factors.includes(a.p),q:factors.includes(a.q)&&a.q!==a.p,phi:a.phi===task.phi,d:a.d===task.d,m:a.m===task.m};feedback.textContent=Object.entries(ok).map(([k,v])=>labels[k]+': '+(v?'richtig':'noch nicht richtig')).join('\n')+(Object.values(ok).every(Boolean)?'\nRSA geknackt!':'');}
 root.querySelector('[data-action="new"]').onclick=()=>reset();select.onchange=()=>reset();root.querySelector('[data-action="check"]').onclick=check;
 fields.oninput=()=>feedback.textContent='';
 root.querySelector('[data-action="hint"]').onclick=()=>{hint=Math.min(hint+1,4);help.textContent=['Teste Primzahlen bis '+Math.floor(Math.sqrt(task.n))+'.','Phi = (p − 1) · (q − 1).','Suche d mit e · d mod Phi = 1.','Berechne c hoch d modulo n durch wiederholtes Quadrieren.'].slice(0,hint).join('\n');};
 root.querySelector('[data-action="solution"]').onclick=()=>{help.textContent=`${task.n} = ${task.p} · ${task.q}\nPhi = ${task.phi}\n${task.e} · ${task.d} mod ${task.phi} = 1\nPrivate Key: (${task.n}, ${task.d})\n${task.c} hoch ${task.d} mod ${task.n} = ${task.m}`;};reset(true);
})();
</script>

**Ersatzaufgabe (falls das Widget nicht angezeigt wird):** Public Key (187, 7), Geheimtext 134. Bestimmen Sie p, q, Phi, d und m.

Kleinster Primfaktor:

[[11]]

Größerer Primfaktor:

[[17]]

Phi:

[[160]]

Privater Exponent:

[[23]]

Klartext:

[[8]]

## Sicherheit und Schlüssellängen

| RSA-Modul | Maximale Dezimalstellen | Einordnung |
|---|---:|---|
| 8 Bit | 3 | Unterricht |
| 512 Bit | 155 | unsicher |
| 1024 Bit | 309 | veraltet |
| 2048 Bit | 617 | verbreitete Mindestgröße für viele Anwendungen |
| 3072 Bit | 925 | höhere klassische Sicherheitsreserve |
| 4096 Bit | 1234 | größere Schlüssel, höherer Aufwand |

Die Stellenzahl ist kein direktes Maß für die Angriffszeit. Die konkrete Schlüssellänge richtet sich nach aktuellen Sicherheitsvorgaben, Schutzdauer und Anwendung. RSA ist nicht quantenresistent.

<div id="rsa-bits"></div>
<script>
(function(){const root=document.getElementById('rsa-bits');if(!root)return;root.innerHTML='<label>Bitlänge: <select>'+[8,16,32,64,512,1024,2048,3072,4096].map(b=>`<option ${b===2048?'selected':''}>${b}</option>`).join('')+'</select></label><p role="status"></p><pre style="white-space:pre-wrap;overflow-wrap:anywhere"></pre>';const s=root.querySelector('select');function update(){const b=Number(s.value),v=((1n<<BigInt(b))-1n).toString();root.querySelector('p').textContent=`Maximal ${v.length} Dezimalstellen. Primfaktoren bei ausgeglichener Größe ungefähr ${b/2} Bit.`;root.querySelector('pre').textContent=v;}s.onchange=update;update();})();
</script>

Der Rechner zeigt die größte darstellbare Ganzzahl der gewählten Bitlänge, keinen tatsächlich erzeugten RSA-Modul.

## RSA in der Praxis – hybride Verschlüsselung

RSA ist im Vergleich zu symmetrischen Verfahren für große Datenmengen ineffizient. Bei einer klassischen hybriden Verschlüsselung erzeugt Alice einen zufälligen symmetrischen Sitzungsschlüssel, schützt ihn mit Bobs öffentlichem RSA-Schlüssel (RSA-OAEP) und verschlüsselt die eigentlichen Daten beispielsweise mit AES-GCM. Bob gewinnt den Sitzungsschlüssel mit seinem privaten Schlüssel zurück.

Moderne Protokolle wie TLS 1.3 verwenden für den Schlüsselaustausch andere Verfahren; RSA kann dort zur Signatur eingesetzt werden. RSA-Verschlüsselung allein beweist nicht die Identität des Absenders. Zertifikate und Signaturen erfüllen andere Aufgaben. Ungepolstertes Toy-RSA ist deterministisch und unsicher, auch bei großen Schlüsseln.

## Aufgabe 7 – Prüfungsnahe Transferfragen

Mit welchem Schlüssel verschlüsselt Alice für Bob?

[( )] Mit ihrem privaten Schlüssel.
[(X)] Mit Bobs öffentlichem Schlüssel.
[( )] Mit Bobs privatem Schlüssel.

Warum kann Eve bei kleinen RSA-Moduln den privaten Schlüssel rekonstruieren?

[( )] Weil der private Schlüssel übertragen wird.
[(X)] Weil sie die Primfaktoren leicht bestimmen und daraus Phi und d berechnen kann.
[( )] Weil RSA symmetrisch arbeitet.

Warum kombiniert man asymmetrische und symmetrische Verfahren?

[(X)] Symmetrische Verfahren sind für große Datenmengen effizienter.
[( )] AES benötigt keinen Schlüssel.
[( )] RSA kann keine Zahlen verschlüsseln.

Welche Aussagen sind richtig?

[[X]] Ein öffentlicher Schlüssel muss authentisch sein.
[[ ]] RSA-Verschlüsselung allein beweist die Identität des Absenders.
[[X]] Echtes RSA benötigt sichere Kodierungs- bzw. Padding-Verfahren.
[[ ]] Die Sicherheit hängt ausschließlich von der Bitlänge ab.

**Offene Transferfrage:** Erklären Sie einem Kunden in drei bis fünf Sätzen, warum der erfolgreiche Angriff auf das Unterrichtsbeispiel nicht ohne Weiteres auf korrekt implementiertes RSA-2048 übertragbar ist.

{{1}}
Musterantwort: Im Unterricht ist das Modul so klein, dass sich seine Primfaktoren leicht bestimmen lassen. Daraus kann man Phi und den privaten Exponenten berechnen. Bei einem korrekt erzeugten RSA-2048-Modul ist die Faktorisierung mit bekannten klassischen Verfahren praktisch nicht durchführbar. Zusätzlich sind sichere Implementierung, Padding und authentische öffentliche Schlüssel erforderlich.

## Zusammenfassung

| Symbol | Bedeutung |
|---|---|
| p, q | unterschiedliche geheime Primzahlen |
| n | RSA-Modul, p · q |
| Phi | (p − 1) · (q − 1) |
| e | öffentlicher Exponent |
| d | privater Exponent, e · d mod Phi = 1 |
| m | Klartext |
| c | Geheimtext |

$$c=m^e\bmod n$$

$$m=c^d\bmod n$$

**Merksatz:** Mit dem öffentlichen Schlüssel des Empfängers verschlüsseln, mit dem zugehörigen privaten Schlüssel entschlüsseln. Die kleinen Zahlen dieser Einheit dienen ausschließlich dem Verständnis.

Weiterführend: [RFC 8017 – PKCS #1](https://www.rfc-editor.org/rfc/rfc8017), [RFC 8446 – TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446).
