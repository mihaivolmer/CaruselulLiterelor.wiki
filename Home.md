<b>Echpa:</b>

Technical Writer

* Dragomir Dragos, 341C5 https://ro.linkedin.com/in/dragosddragomir/en

Developers:

* Ionel Laura, 342C5 https://ro.linkedin.com/in/laura-ionel-039ab3b4

* Gruia Iulia Mihaela, 341C5 https://ro.linkedin.com/in/iulia-mihaela-gruia-343b1560/en

* Volmer Mihai, 341C1 https://ro.linkedin.com/in/mihai-cristian-volmer-881824a7

Testers:

* Popescu Teodor, 341C5 https://ro.linkedin.com/in/doru-popescu-8b4296102

* Andreea Bruma, 341C5 https://ro.linkedin.com/in/andreea-brumă-45238610a/en


<b>Prezentare generală proiect</b>

[Cerinta](http://elf.cs.pub.ro/mps/wiki/proiect/proiect-1#despre-caruselul-literelor)

Ne-am propus sa facem o aplicatie Android care simuleaza un joc de cuvinte.
Aplicatia valideaza cuvinte gasite de utilizator in functie de literele de pe fetele zarurilor.
Validarea este realizata cu ajutorul site-ului [dexOnline](https://dexonline.ro)


<b>Detalii implementare</b>

1. LetterGraphicSetup.java - foloseste un xml(letters.xml) pentru desenarea in interfara grafica a celor 9 zaruri ale jocului
2. Generator.java - clasa in care se genereaza fetele celor 9 zaruri ale jocului - metoda getLetters() genereaza fete noi pentru fiecare zar si le intoarce sub forma de lista
3.  WordUtils.java - clasa contine metode ce implementeaza validarea si cautarea cuvantului
4.  EnterWordButton.java - clasa mapata intr-un xml(httpget.xml) pentru implementarea grafica a butonului
5.  Pop.java - clasa mapata intr-un xml(popwindow.xml) pentru rewprezentarea grafica a ferestrei FinishGame
6.  MainActivity.java - clasa principala care asigura atat partea de view cat si cea de control
7.  WordSearchThread.java - clasa ce cuprinde metode ce implementeaza cautarea cuvantului in dictionar - trimite off-main-thread un query catre dexonline.ro si, in functie de raspuns, afiseaza rezultatul pe ecran

<b>Calcul scor joc</b>

* daca utilizatorul a fosrmat cuvinte ce cuprind litere rare( X, Z, H, J), iar cuvantul este mai lung de 6 litere punctajul se va alcatui dupa formula numarulLitereCuvant + 3*numarulLitereRare
* daca utilizatorul a fosrmat cuvinte ce cuprind litere rare( X, Z, H, J), iar cuvantul este mai scurt de 6 litere punctajul se va alcatui dupa formula numarulLitereCuvant + numarulLitereRare
* altfel punctajul se va calcula ca fiind numarulLitereCuvant


<b>Tehnologii folosite:</b>

* Java
* Android

<b>IDE</b>

* IntelliJ Idea 15

<b>Document SDD</b>

https://docs.google.com/document/d/1saQz2teRTwLPyjgEej_epZUyeqossMwmF71_IIXpfgo/edit?usp=sharing

<b>Minute</b>

https://docs.google.com/document/d/1-vZrZbCS2rngerRpeZ84b2qc7Gs6Uqu0yH9ueXsw9kU/edit?usp=sharing

https://docs.google.com/document/d/1GGcb9_5g9ryxcgAulNQpVm-GfRV14Lz7n9boHm2dS-U/edit?usp=sharing


<b>Grafic Gantt</b>

https://drive.google.com/file/d/0B1NtNP68s0pfQ3lXUm5lYzZzYkU/view?usp=sharing