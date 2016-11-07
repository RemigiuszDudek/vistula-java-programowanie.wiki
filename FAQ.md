[01. W jaki sposób mogę stworzyć projek tak jak tworzyliśmy go na zajęciach?](https://github.com/RemigiuszDudek/vistula-java-programowanie/wiki/FAQ#01-w-jaki-spos%C3%B3b-mog%C4%99-stworzy%C4%87-projek-tak-jak-tworzyli%C5%9Bmy-go-na-zaj%C4%99ciach)
[02. W jaki sposób mogę otworzyć klasę main?](https://github.com/RemigiuszDudek/vistula-java-programowanie/wiki/FAQ#01-w-jaki-spos%C3%B3b-mog%C4%99-stworzy%C4%87-projek-tak-jak-tworzyli%C5%9Bmy-go-na-zaj%C4%99ciach)

# 01. W jaki sposób mogę stworzyć projek tak jak tworzyliśmy go na zajęciach?
1. Otwórz Intellij
2. Z głównego menu wybierz `File -> New -> Project...`
![](https://github.com/RemigiuszDudek/vistula-java-programowanie/blob/master/src/main/resources/pictures/01a.CreateNewProject.png)
3. Pamiętaj by w wybrać odpowiedni tym projektu (lewa cześć okna) - `Maven` -> Next
![](https://github.com/RemigiuszDudek/vistula-java-programowanie/blob/master/src/main/resources/pictures/01b.CreateMavenProject.PNG)
4. Wypełnij `GroupId`, `ArtefactId` -> Next
5. Wypełnij pole `Project Name` znaczącą nazwą
6. Finish

# 02. W jaki sposób mogę otworzyć klasę main?
Przykład klasy main zamieściłem w tym repozytorium [Main.java](https://github.com/RemigiuszDudek/vistula-java-programowanie/blob/master/src/main/java/org/vistula/dudekre/Main.java)
Klasa oczywiście nie musi się nazywać Main, ważne natomiast żeby miała w sobie zdefiniowaną metodę `main` o **dokładnie** takiej sygnaturze:
```
public static void main(String[] args) {
  //coś co ma się dziać po uruchomieniu programu
}
```
Ważne by zaznaczyć, iż do żadnego ćwieczenia nie potrzebujecie tworzyć takiej klasy/metody.