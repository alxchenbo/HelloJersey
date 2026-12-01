
# TP : Développement d'une API REST avec Java, Jersey et Grizzly

## Objectif du TP

L'objectif de ce TP est de créer progressivement une API RESTful autonome en Java. Nous utiliserons **Jakarta RESTful Web Services (JAX-RS)** (implémentation Jersey) et le serveur web léger embarqué **Grizzly**.

---

## Étape 1 : Initialisation du projet

1. Dans votre IDE, reprenez le projet HelloJersey que vous avez initialisé dans le guide d'installation de l'environnement de développment.

---

## Étape 2 : Création du lanceur (Main) et configuration

1. Dans `src/main/resources`, créez un fichier (clic droit/new/file) nommé `application.properties` qui contiendra les URL de notre serveur :

```properties
server.base.uri=http://localhost:8080
server.api.uri=/api
```

2. Créez le package `org.tutorial` dans `src/main/java` (clic droit/new/package).
3. Créez-y la classe `Main` (clic droit/new/java class). Cette classe initialise et démarre le serveur Grizzly en lui attachant notre configuration Jersey. Recopiez le contenu dans votre IDE.

```java
package org.tutorial;

import org.glassfish.grizzly.http.server.CLStaticHttpHandler;
import org.glassfish.grizzly.http.server.HttpServer;
import org.glassfish.jersey.grizzly2.httpserver.GrizzlyHttpServerFactory;
import org.glassfish.jersey.server.ResourceConfig;

import java.io.IOException;
import java.io.InputStream;
import java.net.URI;
import java.util.Properties;
import java.util.logging.Level;
import java.util.logging.Logger;

public class Main {
    private static final Logger LOGGER = Logger.getLogger(Main.class.getName());

    public static void main(String[] args) {
        try {
            final HttpServer httpServer = initServer();
            httpServer.start();

            Runtime.getRuntime().addShutdownHook(new Thread(() -> {
                try {
                    LOGGER.info("Arrêt de l'application...");
                    httpServer.shutdownNow();
                    LOGGER.info("Fermeture terminée.");
                } catch (Exception e) {
                    LOGGER.log(Level.SEVERE, null, e);
                }
            }));

            LOGGER.info("Application démarrée. (Faites CTRL+C pour arrêter)");
            Thread.currentThread().join();

        } catch (InterruptedException | IOException ex) {
            LOGGER.log(Level.SEVERE, null, ex);
        }
    }

    public static HttpServer initServer() {
        Properties props = new Properties();
        try (InputStream input = Main.class.getClassLoader().getResourceAsStream("application.properties")) {
            props.load(input);
        } catch (IOException ex) {
            LOGGER.log(Level.SEVERE, null, ex);
        }

        String baseUri = props.getProperty("server.base.uri");
        String apiUri = baseUri + props.getProperty("server.api.uri");

        final ResourceConfig rc = new ResourceConfig();
        //TODO : ajouter ici la déclaration du BookController
    
        HttpServer httpServer = GrizzlyHttpServerFactory.createHttpServer(URI.create(apiUri), rc);

        CLStaticHttpHandler staticHttpHandler = new CLStaticHttpHandler(Main.class.getClassLoader(), "/static/");
        httpServer.getServerConfiguration().addHttpHandler(staticHttpHandler, "/");

        return httpServer;
    }
}
```

---

## Étape 3 : Création du Contrôleur (Hello World)

Nous allons créer notre premier point d'entrée REST (Endpoint).
Créez la classe `BookController` dans le même package :

```java
package org.tutorial;

import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.Produces;
import jakarta.ws.rs.core.MediaType;

import java.util.logging.Logger;

@Path("/books")
public class BookController {

    private static final Logger LOGGER = Logger.getLogger(BookController.class.getName());

    @GET
    @Produces(MediaType.TEXT_PLAIN)
    @Path("/hello")
    public String hello() {
        LOGGER.info("Hello world !");
        return "Hello World!";
    }
}

```

ajouter dans le Main, dans la méthode initServer() la déclaration du BookController (cherchez le commentaire TODO) : 

```java
rc.register(BookController.class); 
```

**Testez votre application :**

- Lancez la classe `Main` via l'IDE (icone flèche verte) et ouvrez l'url suivante dans votre navigateur `http://localhost:8080/api/books/hello`.

L'affichage doit correspondre au contenu de retour de la méthode `BookController.hello()`, à savoir "Hello World!"

- modifier les texte du return de la méthode, en "Hello [votre surnom ou celui de votre poisson rouge]"
- rafraichir la page du navigateur. Les modifications n'étant pas prises à chaud, il faut redémarrer le serveur (relancer le main, icone verte triangle et flèche) puis rafraichir la page.

---

## Étape 4 : Création du Modèle de Données (Book)

Créez une classe `Book` dans le package `org.tutorial` représentant un livre.
À vous de l'implémenter en suivant ces directives :


- **Attributs privés :** `id` (int), `title` (String), `author` (String).

*hint : vous pouvez utiliser les fonctions de l'IDE pour les méthodes, clic droit/generate. Assurez-vous de cliquer droit à l'endroit de la classe où vous voulez générer le code, cad dans le corps de la classe et non pas en dehors des { }*

- **Constructeur :** Un constructeur prenant ces trois paramètres pour initialiser les attributs.
- **Encapsulation :** Générez les getters (méthodes getXXX qui retourne un attribut) pour tous les attributs.
- **Affichage :** Redéfinissez la méthode `toString()` pour faciliter le débogage.

---

## Étape 5 : Création du DAO (Interface)

Pour interagir avec nos données, nous utilisons le patron de conception Data Access Object (DAO).

- Créez l'interface `BookDAO` avec pour l'instant une unique méthode pour récupérer tous les livres (clic droit/new/java class puis sélectionner Interface dans la liste des choix).
- déclarer une méthode qui servira à la recherche :

```java
    List<Book> findAll();
```

Note : pour que la classe compile, il faut importer le package `java.util.List`

---

## Étape 6 : Création du Mock (Bouchon)

Pour tester notre API sans base de données, nous allons créer une implémentation fictive en mémoire.

- Créez la classe `BookDAOMockImpl` qui implémente l'interface `BookDAO`.
- implémenter la méthode findAll
  - utiliser l'IDE pour le corps de la méthode (regarder le message d'erreur, ou faites clic droit/generate/override methods)
  - créer une nouvelle liste (typer la liste avec Book), ajouter des instances de Book dedans, et faire un return de cette liste.

---

## Étape 7 : Ajout de la méthode getBooks dans le contrôleur

Retournez dans la classe `BookController`.
*À vous d'implémenter un nouvel endpoint pour lister les livres, en suivant ces étapes :*

1. Déclarez un attribut de classe privé instanciant votre DAO : `private BookDAO bookDAO = new BookDAOMockImpl();`
2. Créez une méthode publique `getBooks()` retournant une `List<Book>`.
3. Ajoutez l'annotation `@GET` au-dessus de la méthode.
4. Ajoutez l'annotation `@Produces(MediaType.APPLICATION_JSON)` pour indiquer que le résultat sera du JSON.
5. La méthode renvoit `bookDAO.findAll()`.

*Testez l'URL `http://localhost:8080/api/books` pour voir votre liste de livres en JSON.*

---

## Étape 8 : Création et intégration de la page Web (HTML)

Pour rendre notre application interactive, nous allons utiliser une page web qui appellera notre API.

1. Créez le dossier `src/main/resources/static/`.
2. Placez-y le fichier de base `index.html` qui vous est fourni.
3. Démarrez votre serveur Java.
4. Allez sur `http://localhost:8080/` dans votre navigateur. La page doit s'afficher et, grâce au JavaScript inclus, appeler automatiquement votre API pour afficher la liste des livres de votre `BookDAOMockImpl`.

*(À partir de maintenant, vous devrez tester toutes les nouvelles fonctionnalités de deux manières : directement via l'API, et via cette page Web).*

---

## Étape 9 : Connexion à la Base de Données

### DataSource

- modifier le fichier `application.properties` pour renseigner les informations de la base de données (fichier joint).

### DAO

- Créer une classe `BookDAOImpl` qui implémente `BookDAO`
- Implémenter `findByAll` pour aller requêter la base :
- Créer une connexion de type `java.sql.Connection` par la méthode : `DBManager.getInstance().getConnection()` (DBManager est fourni)
- Créer un objet `java.sql.Statement` à partir de cette connexion en utilisant la méthode: `.createStatement()`
- Exécuter la requête SQL et récupérer un `java.sql.ResultSet` : `rs = statement.executeQuery(« select … ») ;` (voir le fichier books.sql pour la structure de la table)
- Itérer sur le resultSet : `while (rs.next()) {`
- Récupérer le contenu des colonnes, par exemple : `String title = rs.getString("title");`
- Construire la liste de résultats en instanciant des objets `Book` avec les propriétés récupérées de la base.
- Modifiez votre `BookController` pour utiliser cette nouvelle implémentation : Changez `new BookDAOMockImpl()` par `new BookDAOImpl()`.

**Tests :**

- Testez par appel direct à l'API : `http://localhost:8080/api/books`
- Testez via la page web : Rechargez `http://localhost:8080/`. Vérifiez que les livres affichés sont bien ceux de la base de données.

---

## Étape 10 : Ajouter une méthode de recherche par titre

1. Ajoutez la signature suivante dans l'interface `BookDAO` :
`List<Book> findByTitle(String searchText);`
2. Implémentez cette méthode dans votre `BookDAOImpl`, réutilisez et adaptez l'implémentation de la méthode findAll, pour modifier la requête SQL.

*Une classe du projet ne compile plus. Pourquoi ? Que faire ?*

---

## Étape 11 : Paramètre de requête (QueryParam) et formulaire de recherche

Nous allons modifier notre API pour qu'elle gère une recherche facultative par titre, et adapter notre page Web.

**Côté Java (API) :**
*À vous de modifier la méthode `getBooks` du `BookController` :*

1. Ajoutez le paramètre `@QueryParam("title") String title` dans la signature de la méthode.
2. Dans la méthode, ajoutez une condition :

- Si `title` n'est pas nul et n'est pas vide (`!title.isEmpty()`), appelez `bookDAO.findByTitle(title)`.
- Sinon, appelez `bookDAO.findAll()`.

3. Retournez la liste de livres correspondante.

**Côté HTML :**
*À vous de modifier le fichier `index.html` :*

Ajoutez un formulaire de recherche contenant :

- Un champ de texte (`<input type="text">`) avec un attribut id
- Un bouton (`<button>`). Associez un événement on click au bouton pour appeler la méthode `searchByTitle()`. Implémenter le TODO pour récupérer la valeur du champ.

**Tests :**

- **Via API :** Testez l'URL `http://localhost:8080/api/books?title=xxx`.
- **Via Web :** Utilisez le formulaire de votre page web pour rechercher un livre et vérifiez que l'affichage se met à jour.

---

## Étape 12 : Ajouter la création d'un livre (POST)

Enfin, ajoutons la possibilité de créer un livre (via l'envoi d'un formulaire).

**Côté Java (API) :**
Ajoutez la méthode suivante dans `BookController` :

```java
    @POST
    @Consumes("application/x-www-form-urlencoded")
    public void createBook(@FormParam("book_title") String bookTitle, @FormParam("book_author") String bookAuthor) {
        Book book = new Book(0, bookTitle, bookAuthor);
        // Pour ce TP, on se contente de l'afficher dans la console du serveur
        LOGGER.info("Nouveau livre créé : " + book);
    }

```

**Côté HTML :**
*À vous de modifier le fichier `index.html` :*

1. Ajoutez un formulaire de création de livre contenant :

- Un champ `book_title`
- Un champ `book_author`
- Un bouton de soumission

L'action doit pointer vers l'url du controller pour envoyer ces données à l'API avec la bonne méthode REST lors du clic sur le bouton. 

**Tests :**

- **Via Web :** Remplissez le formulaire de création de livre sur votre page web et soumettez-le.
Dans les deux cas, vérifiez la console de votre IDE : le message "Nouveau livre créé :" doit s'y afficher avec les données envoyées !

- **Via API (cURL) :** Dans un terminal, lancez la commande suivante :

```bash
curl -X POST http://localhost:8080/api/books -H "Content-Type: application/x-www-form-urlencoded" -d "book_title=The Great Gatsby&book_author=F. Scott Fitzgerald"

```

## Étape 13 : packaging

pour exporter le projet sous la forme d'un fichier jar autonome, on va packager le code avec un plugin de maven.

Ajouter dans le pom.xml une déclaration `<plugin></plugin>`:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.6.2</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>shade</goal>
            </goals>
            <configuration>
                <transformers>
                    <transformer implementation="org.apache.maven.plugins.shade.resource.ServicesResourceTransformer"/>
                    <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                        <mainClass>org.tutorial.Main</mainClass>
                    </transformer>
                </transformers>
            </configuration>
        </execution>
    </executions>
</plugin>
```

- Dans intelliJ, aller dans le menu run/edit configurations...
- créer une configuration (icone + en haut à gauche), choiri maven
- dans le champ "command line" mettre : "clean install"
- cliquer sur "Run". Le projet se recompile entièrement.
- allez voir le répertoire "target". Il y a deux jar
  - le jar original du projet (qui ne contient que les classes du projet)
  - le "fat jar" qui contient également toutes les dépendances
- stoppez votre serveur s'il tourne, et dans un terminal lancer le serveur depuis le jar :

```bash
java -cp target/HelloJersey-1.0-SNAPSHOT.jar org.tutorial.Main
```

- testez l'application
