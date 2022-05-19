# Workflow működés

## Gradle.yml

Az általunk használt build system-hez (Gradle) tartozó workflow folyamat a [gradle.yml](https://github.com/Uni-Sopron/szta-22t-azul-azure/blob/main/.github/workflows/gradle.yml) fájlban található. 

A workflow lefut minden egyes pull request és push esetén az adott személyekhez tartozó feature branch-en és a `main`-en.

Mivel sok folyamat függ a projekt lefordításától, ezért egy job került csak felvételre, a `build` nevű.

Ebben a kezdeti checkout után, elkezdődik a lintelési folyamat.
Mi a [google-format](https://google.github.io/styleguide/javaguide.html) coding style-t követtük, ennek fejében ezt használja a linter is.
A lintelést alapból pre-commit segítségével oldottuk meg, de mivel több olyan commit is bekerült, ami azt bizonyítja, hogy nem lett mindenkinél használva, ezért a workflow része lett.

Mivel a fejlesztés során jdk 17 lett használva, azzal a verzióval lefut a fordítási folyamat. Ezen folyamat része a tesztelés és a teszt reportok készítése is.

A `Check PMD` nevű folyamat az általunk a repóban használt `ruleset.xml`-ben taglalt saját szabályrendszer szerint leellenőrzi az esetleges code smell-eket, majd erről parancssoros reportot készít.

A `Junit test reporter` folyamat egy öszegzést készít az stdout-ra a JUNIT tesztek sikerességéről. A fordítás során generált xml fájlokból olvassa ki és parszolja az eredményeket.

A `Run Test Coverage` meghívja a saját gradle scriptet, ami a JaCoCo offline instrukcióit használva készít egy reportot a kód tesztekkel való lefedettségével kapcsolatban.

A `Generate JaCoCo Badge` az előző folyamatban generált .csv report fájlból készít státusjelzőket, amikre aztán a README.md-ben hivatkozva vannak.
A "coverage" badge az adott repó lefedettségét jelenti, a "branches" rész pedig  az átlagos branch lefedettséget méri.

A gradle a maventől eltérően nem központi report deployt használ, tehát a generált html alapú reportok elszórva találhatók csak meg. A gradle-ben született erre egy script, ami fordítás során ezeket az elszórt teszt reportokat egyesíti egy mappában.

`
tasks.register<Copy>("collectJacoco") {
    dependsOn("jacocoTestReport")
    from(layout.buildDirectory.dir("reports/jacoco/test/html"))
    include("*")
    include("/**")
    into(layout.buildDirectory.dir("doc/jacoco"))
}
tasks.register<Copy>("collectPMD") {
    from(layout.buildDirectory.dir("reports/pmd"))
    include("*")
    include("/**")
    into(layout.buildDirectory.dir("doc/pmd"))
}
tasks.register<Copy>("collectJavadoc") {
    dependsOn("aggregateJavadoc")
    from(layout.buildDirectory.dir("docs/aggregateJavadoc"))
    include("*")
    include("/**")
    into(layout.buildDirectory.dir("doc/javadoc"))
}

tasks.build {
    finalizedBy("collectPMD")
    finalizedBy("collectJacoco")
    finalizedBy("collectJavadoc")
}
`

Ennek hatására az `app/build/doc` mappában találhatóak a fordítás utáni generált reportok.

A `Collect documentations (Javadoc, PMD, coverage)` nevű folyamat ezt a mappát helyezi ki github pagesre abban az esetben, ha az adott workflow futás a main branch push eseményére következett be. (Nyilván nincs minden egyes branchra külön github pages)

Mivel nincs elérhető státusz badge-t készítő action PMD ellenőrzés eredményre, ezért készítettem egy python scriptet, ami meglévő PMD reportból legenerálja ezt. ([get_badges.py](https://github.com/Uni-Sopron/szta-22t-azul-azure/blob/main/scripts/get_badges.py))

A `Generate PMD Badge (Custom)` folyamat ezt a python scriptet hívja meg.

`Log coverage percentage` action az stdout-ra írja ki a lefedettségi eredményeket.

A workflow végén pedig nincs más hátra, mint az elkészült badge-ket, amik a futás közben készültek, hozzá commitolni a futást kiváltó eseményhez.
Ezt csinálja a `Commit the badges` folyamat.


## release.yml

Ez a workflow akkor fut le, amikor egy `tag`-et pusholunk (git tag version && git push --tags).

Mivel itt nem volt nagy függés semmilyen fordítási eseménytől, ezért 2 job lett használva:
* docker-publish
* make-release

`docker-publish:`

Az első a checkout után belép a Docker Hub fiókba a repóban előzetesen eltárolt secret-eket felhasználva.
Ezután megtörténik a `github/ref/head`-ból származó adatok kinyerése (git tag verzió).
Majd a végén felpusholásra kerül a Docker Hub-ra.
Dockerben történő építésért a `Dockerfile` felel. A kivételek amik a fordításhoz és a futtatáshoz sem kellenek a `.dockerignore` fájlban lettek felsorolva. Itt megjegyzendő, hogy fordítás után, mikor már a konténer a kész artifact-ból indul, a fordításhoz használt eszközök törölhetőek a konténerből, ezáltal csökkentve a konténer méretét, de azzal már nem akartam foglalkozni.

`make-release:`

A kezdeti checkout után a gradle-ben alapból meglévő `jar` scriptet felhasználva helyes metaadatokkal generálunk egy JAR artifactot.
Ezután a tag-ből automatikusan készítünk egy release-t, aminek az assetjei közé elhelyezzük az elkészített jar fájt.

## maven.yml

Alapvetően egy mainből régebben levált branchen (maven) fut le.
Feladata a fordítás és a tesztek futtatása.


