# 01. W jaki sposób mogę utworzyć klasę main?
Przykład klasy z metodą main zamieściłem w niniejszym repozytorium [Main.java](https://github.com/RemigiuszDudek/vistula-java-programowanie/blob/master/src/main/java/org/vistula/dudekre/Main.java)
Klasa oczywiście nie musi się nazywać Main, ważne natomiast żeby miała w sobie zdefiniowaną metodę `main` o **dokładnie** takiej sygnaturze:
```
public static void main(String[] args) {
  //coś co ma się dziać po uruchomieniu programu
}
```
Ważne by zaznaczyć, iż do żadnego ćwieczenia nie potrzebujecie tworzyć takiej klasy/metody.

# 02. Z niewiadomych przyczyn nie działa mi skrót sout
Jak bardzo dużo rzeczy w Intellij, skróty działają kontekstowo. Jeśli w danym kontekście nie ma on sensu (np. poza metodą), Intellij nie będzie podpowidała i będzie to traktowała jako błąd. Zatem gdzie działa skrót `sout`, tylko w ciele metody.

# 03. Jaką polecasz literaturę do Javy? Najlepiej jakąś książkę z ćwiczeniami.
* [Head First Java](http://helion.pl/ksiazki/head-first-java-edycja-polska-rusz-glowa-kathy-sierra-bert-bates,hfjava.htm) - dobra pozycja, przystępnie napisana z dużą ilością ćwieczeń
* [Java for testers](https://leanpub.com/javaForTesters) - przeglądnąłem tylko darmową próbkę na leanpub'ie, nie mniej słyszałem wiele dobrego o tej książce i z próbki widzę, że jest napisana w podobnym duchu jak ja prowadzę zajęcia  no i ma również dużo ćwiczeń - potencjalny minus, nie ma tłumaczenia na język polski
* [Kurs na Udemy - Java for complete beginners](https://www.udemy.com/java-tutorial/) - dobry kurs, niestety tylko po angielsku
* [Kurs na "Kobiety do kodu"](http://kobietydokodu.pl/kurs-javy/) - pomimo "sugerowanej" grupy docelowej ;-), myślę że ów kurs będzie wartościowy dla całej grupy, choć jeśli chodzi o ćwiczenia to trochę słabiej