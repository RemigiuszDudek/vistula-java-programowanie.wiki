Spis pytań
* [01. W jaki sposób mogę stworzyć projek tak jak tworzyliśmy go na zajęciach?](https://github.com/RemigiuszDudek/vistula-java-programowanie/wiki/Tworzenie-projektu-i-Maven#01-w-jaki-spos%C3%B3b-mog%C4%99-stworzy%C4%87-projekt-tak-jak-tworzyli%C5%9Bmy-go-na-zaj%C4%99ciach)
* [02.  Mimo, że używam konwencji nazewnictwa dla Group.ID (np. org.vistula.kowalskij.test) to nie widzę pożądanej struktury folderów w zakładce projekt](https://github.com/RemigiuszDudek/vistula-java-programowanie/wiki/Tworzenie-projektu-i-Maven#02--mimo-%C5%BCe-u%C5%BCywam-konwencji-nazewnictwa-dla-groupid-np-orgvistulakowalskijtest-to-nie-widz%C4%99-po%C5%BC%C4%85danej-struktury-folder%C3%B3w-w-zak%C5%82adce-projekt)
* [03. Dlaczego po otwarciu projektu z zajęć w pliku `pom.xml` wszystko wygląda w porządku (nic nie podkreśla na czerwono), a w momencie stworzenia własnego projektu i skopiowaniu struktury pliku `pom.xml` do swojego pliku `pom.xml` podkreśla mi wersję importowanych frameworków](https://github.com/RemigiuszDudek/vistula-java-programowanie/wiki/Tworzenie-projektu-i-Maven#03-dlaczego-po-otwarciu-projektu-z-zaj%C4%99%C4%87-w-pliku-pomxml-wszystko-wygl%C4%85da-w-porz%C4%85dku-nic-nie-podkre%C5%9Bla-na-czerwono-a-w-momencie-stworzenia-w%C5%82asnego-projektu-i-skopiowaniu-struktury-pliku-pomxml-do-swojego-pliku-pomxml-podkre%C5%9Bla-mi-wersj%C4%99-importowanych-framework%C3%B3w)
* [04. Bardzo przydałaby się dokładniejsza instrukcja odnośnie maven'a](https://github.com/RemigiuszDudek/vistula-java-programowanie/wiki/Tworzenie-projektu-i-Maven#04-bardzo-przyda%C5%82aby-si%C4%99-dok%C5%82adniejsza-instrukcja-odno%C5%9Bnie-mavena)

# 01. W jaki sposób mogę stworzyć projekt tak jak tworzyliśmy go na zajęciach?
1. Otwórz Intellij
2. Z głównego menu wybierz `File -> New -> Project...`
![](https://github.com/RemigiuszDudek/vistula-java-programowanie/blob/master/src/main/resources/pictures/01a.CreateNewProject.png)
3. Pamiętaj by w wybrać odpowiedni tym projektu (lewa cześć okna) - `Maven` -> Next
![](https://github.com/RemigiuszDudek/vistula-java-programowanie/blob/master/src/main/resources/pictures/01b.CreateMavenProject.PNG)
4. Wypełnij `GroupId`, `ArtefactId` -> Next
5. Wypełnij pole `Project Name` znaczącą nazwą
6. Finish
7. Następująca struktura katalogów oraz "goły" `pom.xml` zostaną stworzone
![](https://github.com/RemigiuszDudek/vistula-java-programowanie/blob/master/src/main/resources/pictures/Maven01c-ProjectStructure.PNG)

# 02.  Mimo, że używam konwencji nazewnictwa dla Group.ID (np. org.vistula.kowalskij.test) to nie widzę pożądanej struktury folderów w zakładce projekt
Struktura o której mówisz to pakiety Java'owe. Po stworzeniu projektu ani Maven ani Intellij nie utworzą nam pakietów, trzeba je utworzyć ręcznie. Klikając prawym przyciskiem myszy (lub wciskając skrót CTRL+Insert) na katalog `java` w katalogu `src/main` lub `src/test` w zależności od tego czy chcemy stworzyć pakiet w kodzie produkcyjnym czy też w kodzie testowym.
![](https://github.com/RemigiuszDudek/vistula-java-programowanie/blob/master/src/main/resources/pictures/CreateProject02-CreatePackage.png)

# 03. Dlaczego po otwarciu projektu z zajęć w pliku `pom.xml` wszystko wygląda w porządku (nic nie podkreśla na czerwono), a w momencie stworzenia własnego projektu i skopiowaniu struktury pliku `pom.xml` do swojego pliku `pom.xml` podkreśla mi wersję importowanych frameworków
Najprawdopodobniej konfiguracja Maven'a w Intellij wskazuje na domyślne repozytorium lokalne a nie na to z którego korzystaliśmy na zajęciach. Nie jest to problem, ponieważ biblioteki z których korzystaliśmy na zajęciach są standardowe i bez problemu Maven ściągnie je ze swojego repozytorium centralnego (musisz mieć dostęp do internetu). Jedyne co trzeba zrobić to odświerzyć projekt Maven'owy.
![](https://github.com/RemigiuszDudek/vistula-java-programowanie/blob/master/src/main/resources/pictures/Maven03-Re-importMavenProject.PNG)

# 04. Bardzo przydałaby się dokładniejsza instrukcja odnośnie maven'a
Zainteresowanych odsyłam do materiałów na sieci, Maven jest z nami od bardzo długiego czasu i zebrało się tych materiałów bardzo dużo
* [Tutorial dla początkujących](https://www.tutorialspoint.com/maven/)
* [Oficjalny tutorial Maven'a (dość zaawansowany)](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html)
* [Mnóstwo materiałów na youtube] (https://www.google.pl/search?q=maven+tutorial&ie=utf-8&oe=utf-8&client=firefox-b&gfe_rd=cr&ei=UY4uWMLuHcav8wfEuIT4Bw#q=maven+tutorial&safe=strict&tbm=vid)