Spis pytań
* [Tematy organizacyjne](https://github.com/RemigiuszDudek/vistula-java-programowanie/wiki/Tematy-organizacyjne)
* [Tworzenie projektu i Maven](https://github.com/RemigiuszDudek/vistula-java-programowanie/wiki/Tworzenie-projektu-i-Maven)
* [Java](https://github.com/RemigiuszDudek/vistula-java-programowanie/wiki/Java)
* [04. Wszędzie gdzie czytam o automatach i Selenium piszą o Eclipse i Python](https://github.com/RemigiuszDudek/vistula-java-programowanie/wiki/FAQ#04-wsz%C4%99dzie-gdzie-czytam-o-automatach-i-selenium-pisz%C4%85-o-eclipse-i-python)

# 04. Wszędzie gdzie czytam o automatach i Selenium piszą o Eclipse i Python
Selenium możemy zintegrować zarówno z Python'em jak i z Java'ą (a tak na prawdę to jeszcze z C#, Ruby, JavaScript, Perl). Nie ma większego znaczenia, którą technologię wybierzesz, polecam wybrać tą, w której ekspertów masz dookoła siebie w pracy - chętniej pomogą. Jeśli chodzi o Eclipse .vs. Intellij to również są tylko narzędzia, możemy tworzyć kod w Javie zarówno korzystając z Eclipse'a jak i z Intellij. W tym przypadku także polecam wybrać to narzędzie, które wykorzystujecie w projekcie z tego samego powodu - więcej ludzi, którzy mogą pomóc. 

Do repozytorium dodałem przykładowy [test z użyciem WebDriver'a dla Firefoxa](https://github.com/RemigiuszDudek/vistula-java-programowanie/tree/master/src/test/java/org/vistula/dudekre/webdriver) oraz bardzo podstawowej formy wzorca PageObject (będziemy do niego dochodzić na przyszłych zajeciach), zachęcam do przeglądnięcia. [Tu znajdziecie dokładnie zmiany jakie zrobiłem żeby zaczęło to działać](https://github.com/RemigiuszDudek/vistula-java-programowanie/commit/7ca052078b5be15b7fdfa99c968ec09940475e8f). Testowałem to z Firefox 49.0.2, użyta wersja Selenium Webdriver może nie być kompatybilna z innymi wersjami Firefox'a.
