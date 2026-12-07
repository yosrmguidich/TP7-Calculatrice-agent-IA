# TP7 – Microservices agentiques : Spring AI, MCP et Groq

**Étudiant(e) :** Mguidich Yosr  **Filière :** MPSRCC1  **Matière :** Architecture MicroServices

## 1. Présentation
Un **agent IA** (`assistant-service`, port 8090) permet de dialoguer en français avec la calculatrice. Le LLM (`openai/gpt-oss-120b`, exécuté par Groq) choisit l'outil à appeler. calcul-service et historique-service publient leurs méthodes comme **outils MCP** (`POST /mcp`, annotation `@McpTool`) sans modifier leurs API REST et gRPC. La clé Groq est lue dans la variable d'environnement `GROQ_API_KEY` (jamais dans un fichier ni dans Git).

| Programme | Port | Rôle |
|---|---|---|
| eureka-service | 8761 | Annuaire |
| config-service | 9999 | Serveur de configuration |
| calcul-service | 8081 / 8083 (gRPC 9091 / 9093) | Calculs : REST, gRPC, **serveur MCP** (4 outils) |
| historique-service | 8082 | Historique : REST, **serveur MCP** (3 outils), client gRPC |
| assistant-service | 8090 | **Agent** : ChatClient + client MCP + mémoire |
| gateway-service | 8888 | Passerelle (route `/assistant-service/**`) |

**Lancement :** eureka → config → calcul 8081 → calcul 8083 → historique → assistant → gateway.

## 2. Captures des tests
![GET /outils](images/tp7-1.png)

*Capture 1 – les 6 services fonctionnent.*

![GET /outils](images/tp7-2.png)

*Capture 2 – ajout du API KEY.*

![Dialogue : combien font 8 plus 2](images/tp7-3.png)
![Dialogue : combien font 8 plus 2](images/tp7-4.png)

*Capture 3et4 – `GET /chat? multiplie 6 par 7` : réponse de l'agent et trace `MCP produit 6*7` dans la console de calcul-service.*


## 3. Réponses aux questions

### Partie A
**A.4.1** Le LLM ne connaît l'outil que par son nom et ses descriptions : vide ou trompeuse, il ne sait pas quand l'utiliser ou en choisit un mauvais (ex. appeler `division` pour additionner).
**A.4.2** Fiabilité : un LLM peut halluciner ou se tromper même sur un calcul simple. Rôle des microservices : le calcul appartient à calcul-service (testé, traçable) ; l'agent ne fait que converser et appeler des outils.
**A.4.3** Non : REST et gRPC sont inchangés, MCP est un point d'entrée en plus (`/mcp`). Avantage : on ajoute un type de client sans toucher aux clients existants.
**A.4.4** C'est **historique-service** (outil `enregistrerOperation`) qui appelle calcul-service avec le mécanisme du TP6 : `CalculGrpcClient` (annuaire + `grpc.port`). Sans Groq, il resterait une API et un client MCP, mais l'agent ne comprendrait plus les questions ni ne choisirait d'outil (les outils MCP resteraient utilisables par un autre client).
**A.4.5** Dans le dépôt : nom du serveur MCP, URL des serveurs MCP, nom du modèle, adresse de l'API, température. **Jamais** la clé d'API Groq : c'est un secret, et le dépôt est lisible par quiconque atteint config-service.

### Partie B
**B.1** Points communs : les trois classes délèguent à `Calculatrice`. Différences : protocole et format (HTTP/texte, Protobuf, JSON-RPC de MCP), annotations (`@GetMapping`, `@GrpcService`, `@McpTool`), traitement des erreurs. On ne met pas `@McpTool` sur le contrôleur pour séparer les responsabilités (chaque classe traduit un protocole vers Java).
**B.2** Le message est lu par le **LLM**, qui l'explique à l'utilisateur ; retourner `-1` ou `0` serait pris pour un vrai résultat et donnerait une réponse fausse.
**B.3** <!-- À VÉRIFIER avec votre observation --> Avec la limite à 5000 et un refresh sur 8081, REST, gRPC et MCP acceptent `3000 + 1` sans redémarrage (chacun relit la limite). Pour ne l'écrire qu'une fois : déplacer la vérification dans `Calculatrice`, ou dans une classe `@ConfigurationProperties` partagée.

### Partie C
**C.1** Communs : vérification de l'opérateur, appel à `CalculGrpcClient`, ajout dans `OperationService`, gestion des `StatusRuntimeException`. Pour ne pas les écrire deux fois : déplacer « vérifier + calculer + ajouter » dans `OperationService`, le contrôleur et l'outil MCP ne faisant que présenter le résultat.
**C.2** C'est l'historique qui doit garantir que le résultat enregistré est **juste**. Si l'agent (LLM) calculait puis enregistrait, un résultat erroné pourrait être stocké ; ici le service calcule lui-même avant d'enregistrer.

### Partie D
**D.1** Question 5 : Swagger → passerelle → assistant-service → HTTPS Groq (prompt + 7 outils) → demande d'appel `enregistrerOperation` → MCP `tools/call` (`POST :8082/mcp`) → `CalculGrpcClient` (Eureka : `getInstances("calcul-service")`, lecture de `grpc.port`) → gRPC vers calcul-service (trace) → résultat → `OperationService.ajouter` → résultat de l'outil renvoyé à Groq (HTTPS) → réponse finale remontée. Question 6 : **3** allers-retours vers Groq (un par appel d'outil, ici 2, plus un pour la réponse finale).
**D.2** <!-- À VÉRIFIER avec votre observation --> Question 2 six fois : traces MCP `somme` **uniquement dans 8081** (URL en dur `localhost:8081` dans `assistant-service.properties`, le client MCP ne consulte pas Eureka). Question 5 six fois : traces gRPC `somme` qui **alternent** entre 8081 et 8083 (`CalculGrpcClient` interroge l'annuaire et fait un tour de rôle), comme à l'étape D.4 du TP6.
**D.3** <!-- À VÉRIFIER avec votre observation --> Avec `conversation=autre`, l'agent ne retrouve pas « le résultat de la première » : la mémoire est rangée par `conversationId` et celle-ci est neuve. Pour que la mémoire survive à un redémarrage : un `ChatMemoryRepository` persistant (JDBC) au lieu de la mémoire vive.
**D.4** <!-- À VÉRIFIER avec votre observation --> Sans la consigne « tu ne calcules jamais toi-même », le LLM peut répondre « 10 » seul : plus de trace dans calcul-service. La consigne remise, l'appel d'outil redevient systématique.

### Partie E
**E.1** Question 2 : **2** requêtes HTTP vers Groq (la demande d'outil, puis la réponse finale). Question 1 : **1** requête. La seconde requête de la question 2 contient en plus la demande d'appel de l'assistant et le **résultat de l'outil**.
**E.2** Avec des centaines d'outils, la définition envoyée à chaque question rend le prompt énorme (jetons, coût, latence, quotas) et dégrade la qualité du choix du LLM.

### Partie F
**F.1** D.4 : `http://localhost:8081` (adresse en dur, comme E.2 du TP4). F.2 : `http://localhost:8888/calcul-service` (via la passerelle, comparable à `lb://CALCUL-SERVICE`). C'est la **passerelle** (Gateway + Eureka + LoadBalancer) qui joue, pour MCP, le rôle de LoadBalancer (TP4) et de `CalculGrpcClient` (TP6).
**F.2** Une **affinité de session** (*sticky session*) dans la passerelle : renvoyer toujours un client vers la même instance. Inconvénients : répartition inégale, perte de session si l'instance tombe, configuration plus complexe.
**F.3** Un refresh ne change que ce qui est recréé ou re-lié (beans `@RefreshScope`, `@ConfigurationProperties`, niveaux de log). Les objets créés **une seule fois au démarrage** (serveur MCP, connexions du client MCP, protocole) demandent un redémarrage.

### Questions de synthèse
1. Tableau A.3 → étapes : client D.8 ; programmes D.7 ; dépendances B.1, C.1, D.2 ; configuration B.3, C.3, D.4 ; méthode appelable B.2 et C.2 ; appel entre microservices D.8 (question 5) ; découverte des outils D.7 (`/outils`) ; qui décide D.8 ; mémoire D.8 (question 9) ; erreurs D.8 (questions 4 et 7) ; dépendance externe D.1 et D.7.
2. `GET :8888/assistant-service/chat?question=Enregistre la somme de 1 et 2` : passerelle (consulte Eureka pour ASSISTANT-SERVICE) → assistant-service (REST) → Groq (HTTPS, prompt + outils) → demande d'outil → MCP `POST /mcp` vers historique-service → `CalculGrpcClient` (Eureka + `grpc.port`) → gRPC vers calcul-service → résultat → `OperationService` → résultat MCP → assistant → Groq (HTTPS) → texte final → passerelle → Swagger.
3. REST : client = Swagger/passerelle, contrat = annotations/OpenAPI, adresse = URL ou passerelle. REST + OpenFeign (remplacé) : client = historique-service, contrat = interface `@FeignClient`, adresse = Eureka (`lb://`). gRPC : client = historique-service, contrat = `calcul.proto`, adresse = `DiscoveryClient` + `grpc.port`. MCP : client = assistant-service, contrat = schéma d'outils (`tools/list`), adresse = URL écrite dans le dépôt (ou passerelle).
4. En commun avec historique-service : Spring Boot, client Eureka et inscription, client de configuration, Actuator, springdoc/Swagger, route dynamique, réglages Eureka du dépôt. Différences : Spring AI (OpenAI + client MCP) à la place de gRPC/OpenFeign, aucune logique métier, clé via variable d'environnement, dépendance à Groq. Deux instances derrière la passerelle : possible, mais la mémoire est propre à chaque instance (conversations incohérentes) ; solution : `ChatMemoryRepository` JDBC partagé.
5. Prompt système flou → l'agent calcule lui-même ou répond hors sujet ; description d'outil trompeuse → mauvais outil appelé ; température trop haute → réponses variables ou appels d'outil mal formés.
6. Impossibles (faits par les services) : un résultat de calcul faux, un enregistrement incohérent. Possibles : mauvaise interprétation de la question, mauvais outil ou paramètres, explication erronée, absence d'appel d'outil.
7. L'agent appelle historique et calcul par **MCP** ; historique appelle calcul par **gRPC** ; l'adresse de MCP vient du dépôt (ou de la passerelle), celle de gRPC d'Eureka + `grpc.port`. L'agent n'a besoin ni d'OpenFeign ni de gRPC car il ne parle qu'MCP. Une question d'enregistrement traverse **4 protocoles** : REST (Swagger → passerelle → assistant), HTTPS (Groq), MCP, gRPC.
8. Clé dans GitHub : vol et usage abusif (quotas/identité), exposition permanente dans l'historique Git. En production : Config Server avec `{cipher}`, Vault, ou variables d'environnement injectées. Elle n'est pas dans `calculatrice-config-repo` car ce dépôt est lisible par tous ceux qui atteignent config-service ou la passerelle.
9. L'agent est une classe indépendante du canal ; un canal (Telegram, web…) n'est qu'un adaptateur qui appelle `agent.repondre(conversationId, question)`. Aucune modification de l'agent, des serveurs MCP ni des microservices.
10. `mvn clean package -DskipTests` à la racine, puis : eureka ; config (avec `--spring.cloud.config.server.git.uri=file:///…`) ; calcul 8081 ; calcul 8083 (`--server.port=8083 --spring.grpc.server.port=9093`) ; historique ; puis `set GROQ_API_KEY=…` (Windows) ou `export GROQ_API_KEY=…` et `java -jar assistant-service/target/*.jar` ; enfin gateway.
11. Propriétés ajoutées :
    - `calcul-service.properties` et `historique-service.properties` : `spring.ai.mcp.server.name`, `.version`, `.protocol`, `.type`, `.annotation-scanner.enabled` → **redémarrage**.
    - `assistant-service.properties` : `spring.ai.openai.base-url`, `chat.model`, `chat.temperature` → **redémarrage** ; `spring.ai.mcp.client.streamable-http.connections.*.url`, `client.type`, `toolcallback.enabled` → **redémarrage** ; `logging.level.org.springframework.ai=DEBUG` (E.1) → **simple refresh** ; `spring.ai.mcp.server.protocol=STATELESS` (F.2) → **redémarrage**.
    - **Jamais dans le dépôt** : `GROQ_API_KEY`.
