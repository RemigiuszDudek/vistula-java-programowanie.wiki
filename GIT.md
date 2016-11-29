Spis pytań:
* [Jak interpretować repozytorium GITa?](https://github.com/RemigiuszDudek/vistula-java-programowanie/wiki/GIT#jak-interpretowa%C4%87-repozytorium-gita)
* [Jakie pliki powinny znaleźć się w repozytorium kodu a jakie nie?](https://github.com/RemigiuszDudek/vistula-java-programowanie/wiki/GIT#jakie-pliki-powinny-znale%C5%BA%C4%87-si%C4%99-w-repozytorium-kodu-a-jakie-nie)
* [Jak poinstruować Intelij IDEA aby nie proponowała swoich plików konfiguracyjnych do dodania do GITa?](https://github.com/RemigiuszDudek/vistula-java-programowanie/wiki/GIT#jak-poinstruowa%C4%87-intelij-idea-aby-nie-proponowa%C5%82a-swoich-plik%C3%B3w-konfiguracyjnych-do-dodania-do-gita)


# Jak interpretować repozytorium GITa?
Jedno repozytorium GITowe odpowiada ideowo jednej aplikacji, jeśli rzucicie okiem na konta github'owe organizacji, które wytyczają kierunki rozwoju naszej branży zbaczycie jak bardzo granularne są ich repozytoria:
* [Netflix](https://github.com/Netflix)
* [Spring](https://github.com/spring-projects)

Jeszcze jedna ważna rzecz. Repozytorium po ściągnięciu powinno się bez problemu kompilować i wszystkie testy powinny się odpalać i kończyć sukcesem. Generalnie projekt powinien być stworzony zgodnie z konwencjami o których mówiliśmy na zajęciach.

# Jakie pliki powinny znaleźć się w repozytorium kodu a jakie nie?
W repozytorium powinny znaleźć się wszystkie pliki, które są wymagane do tego by zbudować aplikację czyli:
* kod źródłowy (zarówno produkcyjny jak i testy)
* pliki konfiguracyjne
* pliki/skrypty potrzebne do zbudowania projektu (ex. pom.xml)

Jeśli ktoś zagłębi się w przyszłości w tematykę Continuous Delivery/Deployment zobaczy, że jest jeszcze kilka jakościowo innych rodzajów plików, które powinny się znaleźć w repo.

Co natomiast nie powinno się znaleźć w repozytorium:
* binarki waszego projektu - inne binarki, które są wymagane do przeprowadzenia testów (ex. gecko) czy też do zbudowania projektu (ex. gradle wrapper) są wyjątkami od tej reguły
* pliki konfiguracyjne narzędzia programistycznego (Idea, Eclipse)
* dowolne inne pliki nie związane z projektem

# Jak poinstruować Intelij IDEA aby nie proponowała swoich plików konfiguracyjnych do dodania do GITa?
Mamy na to dwa sposoby

a) dodanie, w głównym katalogu projektu, pliku `.gitignore` zawierającego następujące linie
```
.idea/
target/
*.iml
```

b) Idea w swoim okienku `Version control` udostępnia mechanizm ignorowania plików:
![](https://github.com/RemigiuszDudek/vistula-java-programowanie/blob/master/src/main/resources/pictures/Git03a-Ignore.png)
* Wchodzicie do okienka `Version control`
* Klikacie prawym przyciskiem myszy na plik, ktory chcecie zignorować -> `Ignore...`
* Wyskoczy wam następujące okienko gdzie macie możliwość zignorowania tylko tego pliku, wszystkich plików w określonym katalogu, wszystkich plików spełniających określony pattern (wybierzcie wszystkie pliki z katalogu .idea)
![](https://github.com/RemigiuszDudek/vistula-java-programowanie/blob/master/src/main/resources/pictures/Git03b-Ignore.png)
* Klikacie ok a następnie refresh w oknie `Version control`