**Séance 1**  
**STR - fiche de cadrage**  
**Contexte**  
La Société de Tir de Reims est un club de tir sportif qui accueille des tireurs licenciés. Le club dispose de 16 postes de tir : 15 cibles loisir et 1 cible électronique. Il propose aussi une boutique (munitions, cibles) et la location d’armes à ses membres. Aujourd’hui, tout est géré sur papier et dans des tableaux Excel séparés, ce qui crée des erreurs et des pertes de temps. Le club a besoin d’un système unique pour gérer les réservations, le stock de la boutique et les locations d’armes.  
**Objectifs du projet**  
Développer une application web permettant :  
- Aux licenciés de créer un compte personnel et de se connecter.  
- De consulter les disponibilités des différents pas de tir.  
- De réserver un pas de tir pour un créneau défini (exemple : 1 heure).  
- De modifier ou d'annuler une réservation.  
- Au personnel du club de consulter et gérer les réservations.  
**Acteurs pressentis**  
  
|  |  |  |  
| - | - | - |  
| **Acteur** |  **Rôle** |  **Attente** |  
| **Comité directeur** |  Commanditaire du projet, prend les décisions pour le club |  Avoir une vue d’ensemble de l’activité (réservations, ventes, locations) et réduire les erreurs liées au papier |  
| **Secrétaire** |  Gère les membres, les réservations et le suivi administratif |  Centraliser les informations au même endroit et ne plus recopier entre le cahier et Excel |  
| **Animateurs / instructeurs** |  Encadrent les tireurs sur le pas de tir, gèrent la sortie et le retour des armes louées |  Voir le planning du jour et savoir à tout moment quelle arme est sortie et avec qui |  
| **Adhérents loisir** |  Réservent une cible, louent une arme, achètent en boutique |  Voir les cibles libres et réserver facilement, sans passer par un appel |  
| **Adhérents compétiteurs** |  S’entraînent régulièrement, utilisent souvent la cible électronique |  Pouvoir réserver à l’avance des créneaux réguliers pour préparer leurs compétitions |  
  
   
**Périmètre**  
**Inclus dans le projet :**  
- Création et gestion des comptes utilisateurs avec les informations utiles (nom, numéro de licence, date de fin de validité).  
- Distinction entre compétiteurs et tireurs loisir.  
- La réservation des 16 cibles : voir les créneaux libres, réserver, annuler, déplacer.  
- La gestion du stock de la boutique : entrées, ventes, alerte quand un produit passe sous un seuil.  
- La location d’armes sur place : à saisir en même temps que la réservation du pas de tir, suivre l’historique.  
**Exclu du projet :**  
- Le paiement en ligne et la comptabilité du club.  
- Réservation des armes à distance.  
- La gestion des adhésions annuelles et des licences fédérales (on lit seulement leur validité).  
- L’oanisation des compétitions.  
- L’achat et l’entretien des armes du club.  
- Le site internet de présentation du club.  
**Un irritant concret**  
Un adhérent loisir se met d’accord à l’oral avec un animateur pour avoir la cible électronique le lendemain à 14h pour la tester. Mais un compétiteur avait déjà réservé la cible au même créneau auprès de la secrétaire, qui l’avait notée dans son tableau Excel. L’animateur et la secrétaire n’ont aucun moyen de voir les réservations de l’autre. Le lendemain, les deux adhérents se présentent en même temps : cela crée des tensions entre eux et avec l’équipe du club, et l’un des deux doit se cantonner à tirer sur cible carton.  
**Contraintes**  
- Application accessible depuis un navigateur web.  
- Compte utilisateur obligatoire pour réserver.  
- Un pas de tir ne peut pas être réservé deux fois sur le même créneau.  
- Les compétiteurs sont prioritaires pour la réservation de la cible électronique.  
- Les locations d'armes et les achats s'effectuent uniquement au club.  
- Protection des données personnelles conformément au PD.  
**Livrables attendus**  
- Une application web de réservation.  
- Une base de données contenant les comptes et les réservations.  
- Une interface d'administration pour le personnel du club.  
- Une documentation utilisateur simplifiée.  
   
   
   
**Séance 2**  
**STR - MCD**  
**Rédigez 8 à 12 règles de gestion précises**
  
1 Compte. Chaque membre du club possède un compte personnel. On enregistre : nom, prénom, adresse e-mail (unique), mot de passe, numéro de licence et date de fin de validité de la licence. Un compte est obligatoire pour réserver.
  
2 Catégorie. Chaque membre est soit loisir, soit compétiteur. Il n'a qu'une seule catégorie à la fois.  

3 Rôle. Chaque compte a un seul rôle : adhérent, animateur, secrétaire ou comité. Seuls l'animateur, la secrétaire et le comité peuvent voir et gérer les réservations de tous les membres.
  
4 Licence valide. Un membre ne peut réserver un poste ou louer une arme que si sa licence est encore valide à la date du créneau.  

5 Postes de tir. Le club possède 16 postes de tir, numérotés de 1 à 16. Chaque poste a un type : loisir (15 postes, cible carton) ou électronique (1 poste). 

6 Créneau et réservation. Un créneau dure 1 heure. Il est défini par une date et une heure de début, pendant les heures d'ouverture du club. Une réservation concerne un membre, un poste et un créneau. Un membre peut faire plusieurs réservations, par exemple un compétiteur qui réserve des créneaux réguliers.  

7 Pas de double réservation. Un poste ne peut être réservé qu'une seule fois sur un même créneau.  

8 Priorité sur la cible électronique. Un compétiteur peut réserver la cible électronique jusqu'à 30 jours à l'avance. Un adhérent loisir ne peut la réserver qu'à partir de 48 heures avant le créneau, si elle est encore libre.  

9 Modifier ou annuler. Le membre, ou le personnel, peut modifier une réservation (changer de poste ou de créneau) ou l'annuler, jusqu'au début du créneau. On enregistre la date à laquelle la réservation a été faite.  

10 Location d'armes. Une arme du club se loue uniquement sur place, par un membre, pour un créneau où il a une réservation. Une arme ne peut être louée qu'à un seul membre sur un même créneau. On note l'heure de sortie et l'heure de retour de l'arme. L'heure de retour reste vide tant que l'arme n'est pas rendue. L'historique des locations est conservé.  

11 Stock de la boutique. Un produit (munitions ou cibles) a un libellé, un type, un prix de vente, une quantité en stock et un seuil d'alerte. Chaque entrée de stock (date, quantité) concerne un seul produit et augmente le stock. Une alerte s'affiche quand la quantité en stock passe sous le seuil.  

12 Vente. Une vente se fait uniquement au club, à un seul membre, à une date donnée. Elle contient un ou plusieurs produits. Pour chacun, on note la quantité vendue et le prix unitaire au moment de la vente, car le prix peut changer ensuite. Une vente diminue le stock.  


**2. Identifiez les associations et justifiez chaque cardinalité**  
**Associations du projet STR**  
  
|  |  |  |  |  |  
| - | - | - | - | - |  
| **Entité A** |  **Cardinalité A** |  **Association** |  **Cardinalité B** |  **Entité B** |  
| MEMBRE |  0,N |  EFFECTUER |  1,1 |  RESERVATION |  
| RESERVATION |  1,1 |  CONCERNER |  0,N |  POSTE_TIR |  
| RESERVATION |  1,1 |  PLANIFIER |  0,N |  CRENEAU |  
| RESERVATION |  0,N |  DONNER_LIEU |  1,1 |  LOCATION |  
| LOCATION |  1,1 |  PORTER_SUR |  0,N |  ARME |  
| MEMBRE |  0,N |  REALISER |  1,1 |  VENTE |  
| VENTE |  1,N |  CONTENIR |  0,N |  PRODUIT |  
| PRODUIT |  0,N |  REAPPROVISIONNER |  1,1 |  ENTREE_STOCK |  
  
   
**Associations du projet STR**  
  
|  |  |  |  |  |  
| - | - | - | - | - |  
| **Entité A** |  **Cardinalité A** |  **Association** |  **Cardinalité B** |  **Entité B** |  
| **MEMBRE** |  **0,N** |  **EFFECTUER** |  **1,1** |  **RESERVATION** |  
| **RESERVATION** |  **1,1** |  **CONCERNER** |  **0,N** |  **POSTE_TIR** |  
| **RESERVATION** |  **1,1** |  **PLANIFIER** |  **0,N** |  **CRENEAU** |  
| **RESERVATION** |  **0,N** |  **DONNER_LIEU** |  **1,1** |  **LOCATION** |  
| **LOCATION** |  **1,1** |  **PORTER_SUR** |  **0,N** |  **ARME** |  
| **MEMBRE** |  **0,N** |  **REALISER** |  **1,1** |  **VENTE** |  
| **VENTE** |  **1,N** |  **CONTENIR** |  **0,N** |  **PRODUIT** |  
| **PRODUIT** |  **0,N** |  **REAPPROVISIONNER** |  **1,1** |  **ENTREE_STOCK** |  
  
   
**Justification des cardinalités**  
**Association 1 – EFFECTUER**  
**`MEMBRE (0,N) ─── EFFECTUER ─── (1,1) RESERVATION`**  
- **MEMBRE (0,N) : un membre peut posséder un compte sans effectuer de réservation ou effectuer plusieurs réservations.**  
- **RESERVATION (1,1) : une réservation appartient obligatoirement à un seul membre.**  
**Association 2 – CONCERNER**  
**`RESERVATION (1,1) ─── CONCERNER ─── (0,N) POSTE_TIR`**  
- **RESERVATION (1,1) : une réservation concerne obligatoirement un seul poste de tir.**  
- **POSTE_TIR (0,N) : un poste peut ne jamais être réservé ou faire l'objet de plusieurs réservations sur des créneaux différents.**  
**Association 3 – PLANIFIER**  
**`RESERVATION (1,1) ─── PLANIFIER ─── (0,N) CRENEAU`**  
- **RESERVATION (1,1) : une réservation concerne obligatoirement un seul créneau.**  
- **CRENEAU (0,N) : un créneau peut être libre ou contenir plusieurs réservations sur différents postes de tir.**  
**Association 4 – DONNER_LIEU**  
**`RESERVATION (0,N) ─── DONNER_LIEU ─── (1,1) LOCATION`**  
- **RESERVATION (0,N) : une réservation peut ne nécessiter aucune location si le membre possède sa propre arme, ou donner lieu à plusieurs locations.**  
- **LOCATION (1,1) : une location doit obligatoirement être rattachée à une seule réservation existante.**  
**Association 5 – PORTER_SUR**  
**`LOCATION (1,1) ─── PORTER_SUR ─── (0,N) ARME`**  
- **LOCATION (1,1) : chaque location concerne une seule arme.**  
- **ARME (0,N) : une arme peut ne jamais être louée ou être louée plusieurs fois sur des créneaux différents.**  
**Association 6 – REALISER**  
**`MEMBRE (0,N) ─── REALISER ─── (1,1) VENTE`**  
- **MEMBRE (0,N) : un membre peut ne jamais effectuer d'achat ou effectuer plusieurs achats dans la boutique.**  
- **VENTE (1,1) : une vente est obligatoirement associée à un seul membre.**  
**Association 7 – CONTENIR**  
**`VENTE (1,N) ─── CONTENIR ─── (0,N) PRODUIT`**  
- **VENTE (1,N) : une vente contient obligatoirement au moins un produit et peut en contenir plusieurs.**  
- **PRODUIT (0,N) : un produit peut n'avoir jamais été vendu ou apparaître dans plusieurs ventes.**  
**Cette association possède deux propriétés : `quantite_vendue` et `prix_unitaire_vente`.**  
**Association 8 – REAPPROVISIONNER**  
**`PRODUIT (0,N) ─── REAPPROVISIONNER ─── (1,1) ENTREE_STOCK`**  
![MCD](./STR_MCD.png)
