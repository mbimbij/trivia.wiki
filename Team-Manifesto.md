Pourquoi ce projet :
1. Showcase mes compétences, à autrui et à moi même
2. Être un "exemplar" de la manière dont je veux travailler concrètement
3. Bac à sable pour tester des (bonnes) pratiques de "Software Engineering", typiquement le ISE playbook de Microsoft en tant que point de départ
4. Gagner confiance et développer ma capacité à faire
5. "Keep me honest" à propos de ce que je sais faire

Les principes et valeurs : 
* **Collective Ownership**
  * Tout appartient à tous : Il est encouragé que tout le monde soit curieux, s'approprie et cherche à contribuer à absolument TOUS les aspects du projet: fonctionnel, technique, gestion.
  * Monomaniaques : Celleux qui cherchent à rester sur un seul domaine d'expertise sont aussi bienvenu-e-s.
  * Responsables : Cependant, chaque aspect a un-e ou plusieurs responsables à un moment donné. Ils sont au moins RA en termes de RACI. Ils sont aussi chargés de diffuser la connaissance. Il est encouragé à ce que ces responsables tournent parmi les membres de l'équipe, les plus compétents aidant les moins compétents à devenir responsables. 
* **Respect** : 
  * Humilité : respecter les écarts d'expertise et d'expérience, dans les 2 sens. Nous sommes fondamentalement égaux, personne n'est plus ou moins important.
  * Ecoute : tout le monde est entendu, aussi bien en termes d'idée, propositions, plan, qu'en termes de feedback : positif ou négatif, sur les aspects technique, fonctionnel, organisationnels, humain.
  * Donner une chance à autrui : de corriger une erreur, une action, inappropriée, sans jugement, sans réprimande, sans attribuer d'intention négative.
  * Communication non violente : observation vs évaluation, sentiment vs interprétation, besoins et responsabilité de ses propres sentiments, demander vs exiger. Recevoir et écouter
  * Les 4 accords : parole impeccable, ne pas prendre les choses personnellement, ne pas faire d'hypothèse, faire de son mieux 
* **Collaboration**
  * cf agile manifesto: Face to Face Communication is the best way to share information.
  * Pair & Mob Programming sont les bienvenus
  * Réserver des créneaux dans la semaine pour des échanges dans l'équipe : tech, fonctionnel, orga
* **Transparence**
  * Désaccord : Ne pas cacher un désaccord, technique, fonctionnel, organisationnel ou humain.
  * Critiques : Savoir les exprimer et les recevoir, dans le respect.
  * Démocratie : Toute décision doit être prise publiquement et tous les membres peuvent participer au-x débats et décisions : session ad-hoc, groupe de travail, retrospectives, etc. 
* **Craftspersonship**
  * TDD - Test-First
  * Pair & Mob Programming
  * <u>à compléter</u>
* **PR sizing**
  * Keep them as small as possible
  * Single focus - ne pas mélanger ajout fonctionnel et (grosse) refacto
  * Rester pragmatique - les petites refactos opportunistes mélées aux changes, ça passe. 
* **Branching** 
  * gitflow
  * `<user alias>/[feature/bug/hotfix]/<work item ID>_<title>`, ex: `dickinson/feature/FIT-271_add_more_cowbell`
  * <u>à revisiter</u>
* **Commit standards** : 
  * On utilisera la convention "Conventional Commits"
  * <u>à revisiter</u>
* **Clean Code**
  * On essaie de suivre, autant que faire se peut, les principes de Clean Code
  * <u>à revisiter</u>, produire un exemplar de code suivant ces principes
* **Pair/Mob Programming** : Très largement favorisé. La meillere manière de diffuser des pratiques, du design, etc.
* **Release Process** 
  * tests de composant lors du build
  * tests niveau composant et système après déploiement sur un env, rollback et notification si échec
  * approbation manuelle pour déploiement en prod
  * blue-green / canary et contrôle de bascule du traffic à prévoir <u>à revisiter</u> (patterns de déploiement sûrs)
  * single-click rollback
  * roll back automatiques <u>à revisiter</u> (sous quelles conditions on rollback, notifications on fait quoi du code ?)
* **Code Review**
  * expedite: pas d'approbation si trivial ou particulièrement urgent.
  * etiquette de review <u>à revisiter</u> (show-stopper ou pas, reporter à PR de follow-up, ouverture de ticket, etc.)
* **Action Readiness**
  * cf Definition of Ready pour rentrer un ticket dans le backlog
  * cf page dédiée pour "Definition of Done" 
  * Acceptance Criteria <u>à revisiter</u>
* **TDD** : Absolument
* **Test Coverage** : discussion & spike à prévoir sur un pourcentage minimum et une inclusion ou non à une quality gate.  
* **Dimensions in Testing** : 
  * fonctionnels : unit, "integration", composant, système / e2e, acceptance (à quel-s niveau)
  * cross-fonctionnels : perf (à détailler), 
* **Build process**
  * branche principale doit TOUJOURS être verte et prête à livrer à tout moment
  * éxécution du build sur toutes les branches et toutes les PRs
  * "single action"
* **Bug fix**
  * Clean your own mess. Qqun d'autre peut s'en occuper, mais ça n'est ni attendu, ni demandé, sauf circonstances exceptionnelles.
* **Technical debt**
  * On évite d'en créer autant que possible
  * On se permet de le faire : création d'un ticket de remboursement de dette technique. Peut nécessiter un spike technique. Gouvernance à prévoir
* **Refactoring**
  * Au fil de l'eau pour les refactos simples
  * Ticket quand c'est plus long ou si ça nécessite un spike technique
  * Quid de quand on tend plus vers le redesign / rearchitecture ? Ateliers, spikes, POCs et tickets à prévoir
* **Agile Documentation**
  * Replace Documentation with Automation as much as possible
  * <u>à revisiter</u>
* **Efficient Documentation**
  * TBD
* **Definition of Fun** : balek en vrai
