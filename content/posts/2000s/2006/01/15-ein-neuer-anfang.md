---
title: "Ein neuer Anfang"
date: 2006-01-15
language: "de"
slug: "ein-neuer-anfang"
aliases:
  - "/wiki/Ein_neuer_Anfang"
tags:
  - Nodix
  - internal
  - Deutsch
  - dsa4wk
  - Das Schwarze Auge
---

Alles, was aufwändiger ist als ein Blog scheint zur Zeit nicht zu
funktionieren.

Wie viele von Euch wissen, verfolge ich seit langem das Ziel, ein
Programm zu erstellen, welches beim Spielen von DSA in der vierten
Edition Spielern und Spielleitern zur Hand geht. Wie ebenfalls die
meisten wissen, war das Projekt leider die letzten Monate tot. Dies
hatte mehrere Gründe: einerseits habe ich schlichtweg viel weniger Zeit
als früher, und schließlich habe ich mich mit den Aufgaben beim DSA4
Werkzeug übernommen. Ich wollte sowohl das Programm erstellen - in allen
Aspekten, Datenhaltung, User Interface, Logos, als auch die dazugehörige
Website betreuen, als auch die Dokumentation schreiben, als auch eine
Softwarebibliothek in C++ erstellen, die für DSA4-Tools gedacht ist, als
auch die Druckausgabe verfeinern, als auch das XML-Format definieren,
als auch die entstehende Community verwalten. Das mag eine ganz kurze
Zeit funktioniert haben -- aber es musste, als ich meinen Beruf
angetreten habe, schief gehen. Dummerweise liebe ich auch noch meinen
Beruf, was mich zwar persönlich erfreut, aber der Entwicklung des DSA4
Werkzeugs nicht gut tut.

Ich werde in diesem Blog anfangen, die weitere Entwicklung des DSA4
Werkzeugs nach außen zu präsentieren. Dies ist ein vorläufiger Ersatz
für eine echte Website, die einen Community-Prozess erlaubt. Aber diese
Website werde ich nicht aufstellen. Ebenso werde ich tatsächlich nur
wenige Emails im Zusammenhang mit dem DSA4 Werkzeug ausführlich
beantworten. Ich brauche jemanden, der sich bereit erklärt, eine
dazugehörige Website zu pflegen, und jemanden, der mir bei der
Community helfen will. Ich erinnere mich, dass ich früher teilweise mehr
Zeit in die Website und die Beantwortung von Emails investiert habe, als
in die eigentliche Entwicklung. Dies muss ich diesmal vermeiden. Die
Community war großartig\! Ich brauche bloß an Leute wie Twel oder
Wolfgang denken, die unglaubliches geleistet haben. Wer sich berufen
fühlt, zu helfen, melde sich bitte bei mir.

Damit klar ist: ich werde auch in Zukunft nicht auf magische Weise mehr
Zeit haben. Aber meine Erfahrungen in Industrie und Forschung, sowie das
Wissen und die Erfahrung, die ich inzwischen über Open Source Community
Prozesse und Software Engineering angesammelt habe, erlauben mir -- so
die Hoffnung -- einige Fehler der ersten zwei Versionen des DSA4
Werkzeugs zu vermeiden. Die Architektur des alten DSA4 Werkzeugs war
sehr durchdacht, und extrem flexibel. Leider war sie auch sehr
kompliziert: metatemplate-Programmierung in C++ ist megacool, aber es
macht den Einstieg für andere nicht gerade einfach. Einer der Gründe,
warum es in den Monaten der aktiven Entwicklung keine 100 Zeilen von
anderen Entwicklern in den Quelltext geschafft haben, oder warum niemand
das Projekt aufgegriffen hat, nachdem ich offensichtlich nicht mehr
weiterarbeitete. Dies wird der Hauptpunkt, den ich angreifen werde.

In den nächsten Tagen - ja, wirklich, Tagen - werde ich hier anfangen,
in Blogeinträgen die neue Architektur zu skizzieren, sowie diverse
Punkte auflisten. Zu einem Zeitplan möchte ich mich nicht durchringen,
wann das Programm fertig wird. Aber ich kann versprechen, dass ein neuer
Anfang gemacht ist. Warum? Weil das nicht Absicht ist, sondern auf
erstem Code beruht. Zugegeben, bisher nur auf meiner Platte. Aber sobald
es vorzeigbar ist, auch wieder auf SourceForge im CVS.
