Spis pytań
* [00. Jaki jest termin oddawania zadań domowych?](https://github.com/RemigiuszDudek/vistula-java-programowanie/wiki/FAQ#00-jaki-jest-termin-oddawania-zada%C5%84-domowych)
* [01. W jaki sposób mogę stworzyć projek tak jak tworzyliśmy go na zajęciach?](https://github.com/RemigiuszDudek/vistula-java-programowanie/wiki/FAQ#01-w-jaki-spos%C3%B3b-mog%C4%99-stworzy%C4%87-projek-tak-jak-tworzyli%C5%9Bmy-go-na-zaj%C4%99ciach)
* [02. W jaki sposób mogę utworzyć klasę main?](https://github.com/RemigiuszDudek/vistula-java-programowanie/wiki/FAQ#02-w-jaki-spos%C3%B3b-mog%C4%99-outworzy%C4%87-klas%C4%99-main)
* [03. Z niewiadomych przyczyn nie działa mi skrót sout](https://github.com/RemigiuszDudek/vistula-java-programowanie/wiki/FAQ#03-z-niewiadomych-przyczyn-nie-dzia%C5%82a-mi-skr%C3%B3t-sout)
* [04. Wszędzie gdzie czytam o automatach i Selenium piszą o Eclipse i Python](https://github.com/RemigiuszDudek/vistula-java-programowanie/wiki/FAQ#04-wsz%C4%99dzie-gdzie-czytam-o-automatach-i-selenium-pisz%C4%85-o-eclipse-i-python)
* [05. Jaką polecasz literaturę do Javy? Najlepiej jakąś książkę z ćwiczeniami](https://github.com/RemigiuszDudek/vistula-java-programowanie/wiki/FAQ#05-jak%C4%85-polecasz-literatur%C4%99-do-javy-najlepiej-jak%C4%85%C5%9B-ksi%C4%85%C5%BCk%C4%99-z-%C4%87wiczeniami)


# 00. Jaki jest termin oddawania zadań domowych?
Umówmy się na "tydzień przed następnym zjazdem", żebym miał czas na sparwdzenie i poprawienie wszystkich prac. Czyli tak by się kształtował grafik
* 06.11 dzień 1 -> zadanie domowe do 27.11
* 04.12 dzień 2 -> zadanie domowe do 08.01
* 14.01 dzień 3 -> brak zadania domowego

Jeśli ktoś nie zdoła przesłać zadania domowego w wskazanym terminie, konsekwencją będą następujące:
* ja mogę nie mieć czasu sprawdzić, 
* dana osoba nie będzie wiedziała czy idzie w dobrym kierunku oraz czy zrozumiała dobrze materiał dnia pierwszego
* bez dobrego opanowania materiału dnia pierwszego znacząco utrudnione będzie wejście w dzień drugi
* dana osoba wyniesie z zajęć dużo mniej niż by mogła wynieść

# 01. W jaki sposób mogę stworzyć projek tak jak tworzyliśmy go na zajęciach?
1. Otwórz Intellij
2. Z głównego menu wybierz `File -> New -> Project...`
![](https://github.com/RemigiuszDudek/vistula-java-programowanie/blob/master/src/main/resources/pictures/01a.CreateNewProject.png)
3. Pamiętaj by w wybrać odpowiedni tym projektu (lewa cześć okna) - `Maven` -> Next
![](https://github.com/RemigiuszDudek/vistula-java-programowanie/blob/master/src/main/resources/pictures/01b.CreateMavenProject.PNG)
4. Wypełnij `GroupId`, `ArtefactId` -> Next
5. Wypełnij pole `Project Name` znaczącą nazwą
6. Finish

# 02. W jaki sposób mogę utworzyć klasę main?
Przykład klasy z metodą main zamieściłem w niniejszym repozytorium [Main.java](https://github.com/RemigiuszDudek/vistula-java-programowanie/blob/master/src/main/java/org/vistula/dudekre/Main.java)
Klasa oczywiście nie musi się nazywać Main, ważne natomiast żeby miała w sobie zdefiniowaną metodę `main` o **dokładnie** takiej sygnaturze:
```
public static void main(String[] args) {
  //coś co ma się dziać po uruchomieniu programu
}
```
Ważne by zaznaczyć, iż do żadnego ćwieczenia nie potrzebujecie tworzyć takiej klasy/metody.

# 03. Z niewiadomych przyczyn nie działa mi skrót sout
Jak bardzo dużo rzeczy w Intellij, skróty działają kontekstowo. Jeśli w danym kontekście nie ma on sensu (np. poza metodą), Intellij nie będzie podpowidała i będzie to traktowała jako błąd. Zatem gdzie działa skrót `sout`, tylko w ciele metody.

# 04. Wszędzie gdzie czytam o automatach i Selenium piszą o Eclipse i Python
Selenium możemy zintegrować zarówno z Python'em jak i z Java'ą (a tak na prawdę to jeszcze z C#, Ruby, JavaScript, Perl). Nie ma większego znaczenia, którą technologię wybierzesz, polecam wybrać tą, w której ekspertów masz dookoła siebie w pracy - chętniej pomogą. Jeśli chodzi o Eclipse .vs. Intellij to również są tylko narzędzia, możemy tworzyć kod w Javie zarówno korzystając z Eclipse'a jak i z Intellij. W tym przypadku także polecam wybrać to narzędzie, które wykorzystujecie w projekcie z tego samego powodu - więcej ludzi, którzy mogą pomóc. 

Do repozytorium dodałem przykładowy [test z użyciem WebDriver'a dla Firefoxa](https://github.com/RemigiuszDudek/vistula-java-programowanie/tree/master/src/test/java/org/vistula/dudekre/webdriver) oraz bardzo podstawowej formy wzorca PageObject (będziemy do niego dochodzić na przyszłych zajeciach), zachęcam do przeglądnięcia. [Tu znajdziecie dokładnie zmiany jakie zrobiłem żeby zaczęło to działać](https://github.com/RemigiuszDudek/vistula-java-programowanie/commit/7ca052078b5be15b7fdfa99c968ec09940475e8f). Testowałem to z Firefox 49.0.2, użyta wersja Selenium Webdriver może nie być kompatybilna z innymi wersjami Firefox'a.

# 05. Jaką polecasz literaturę do Javy? Najlepiej jakąś książkę z ćwiczeniami.
* [Head First Java](http://helion.pl/ksiazki/head-first-java-edycja-polska-rusz-glowa-kathy-sierra-bert-bates,hfjava.htm) - dobra pozycja, przystępnie napisana z dużą ilością ćwieczeń
* [Java for testers](https://leanpub.com/javaForTesters) - przeglądnąłem tylko darmową próbkę na leanpub'ie, nie mniej słyszałem wiele dobrego o tej książce i z próbki widzę, że jest napisana w podobnym duchu jak ja prowadzę zajęcia  no i ma również dużo ćwiczeń - potencjalny minus, nie ma tłumaczenia na język polski
* [Kurs na Udemy - Java for complete beginners](https://www.udemy.com/java-tutorial/) - dobry kurs, niestety tylko po angielsku
* [Kurs na "Kobiety do kodu"](http://kobietydokodu.pl/kurs-javy/) - pomimo "sugerowanej" grupy docelowej ;-), myślę że ów kurs będzie wartościowy dla całej grupy, choć jeśli chodzi o ćwiczenia to trochę słabiej