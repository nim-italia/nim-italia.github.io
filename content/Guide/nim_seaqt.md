---
title: "Nim Sea-Qt: interfacce grafiche con Nim e Qt"
draft: false
---
***Scritto da [Andrea Martin](https://sites.google.com/view/martinix/home)***

Prima o poi arriva per tutti il momento in cui la riga di comando non basta più: si vuole una finestra, qualche pulsante, una manopola da girare, magari un menù. Chi arriva da Python probabilmente ha usato PyQt e ricorda quanto fosse piacevole costruire interfacce con le Qt. Ebbene, ora si può fare anche in Nim, grazie a **[nim-seaqt](https://github.com/seaqt/nim-seaqt)**, un binding delle Qt6 che funziona sia su Linux che su Windows.

La libreria è ancora giovane e, come spesso succede, di documentazione ed esempi in giro ce ne sono pochi. Per questo ho raccolto in un manuale tutto quello che ho imparato usandola, con tanti esempi commentati riga per riga, partendo da zero fino ad arrivare a finestre più complesse.

## Quanto è difficile?

Molto meno di quanto si possa pensare. Questa è una finestra completa, pronta per essere compilata:

{{< highlight nim >}}
import seaqt/[qapplication, qdialog]

let
  _ = QApplication.create()   # inizializza la libreria Qt
  dwin = QDialog.create()     # crea la finestra
dwin.resize(300, 150)
dwin.show()
quit QApplication.exec().int  # ciclo della finestra
{{< / highlight >}}

Sette righe e la finestra è sullo schermo. Vuota, certo, ma questa è la struttura base che poi si riempie di widget: label, pulsanti, spinbox, tabelle, menù, toolbar...

## Segnali e slot, senza mal di testa

Il cuore di ogni interfaccia grafica sono gli eventi: premo un pulsante, giro una manopola e succede qualcosa. Nelle Qt questo meccanismo si chiama *signal/slot*. Il sistema nativo di nim-seaqt funziona bene, ma per programmi più grandi l'ho trovato un po' scomodo, così ho scritto delle piccole macro (**qtconnect**) che rendono il tutto più leggibile, molto simile a quello che si fa in PyQt:

{{< highlight nim >}}
connect(bot_1, onClicked, cambiaTesto, "Bottone 1")
connect(bot_2, onClicked, cambiaTesto, "Bottone 2")
{{< / highlight >}}

Due pulsanti, una sola procedura, e a ognuno si passa direttamente il proprio argomento. Le macro, insieme ad altri piccoli strumenti, le trovate in [seaqt-tools](https://github.com/Martinix75/seaqt-tools).

## Cosa trovate nel manuale

- **Installazione** su Linux e su Windows (con MSYS2), compreso come creare un eseguibile autonomo da distribuire senza far installare le Qt a nessuno.
- **Finestre di dialog**: dalla finestra vuota ai layout, i segnali/slot, fino alle dialog "dump", "standard" e "smart", modali e non modali.
- **MainWindow**: menù, toolbar, azioni con icone e un po' di automazione.
- **Layout avanzati**: tab, stacked widget, finestre estese e splitter.

Il tutto in circa settanta pagine, con un indice analitico per ritrovare velocemente widget e procedure.

Non vuole essere un libro di testo, ma una guida pratica per chi vuole iniziare a creare le proprie GUI in Nim senza perdere giorni a capire da dove cominciare.

Il manuale (versione 1.0.0), con i sorgenti, lo trovate qui: <https://github.com/Martinix75/manualiNim/tree/main/NimSeaQt>

Spero vi incuriosisca e vi sia utile. Buona lettura e buone finestre!
