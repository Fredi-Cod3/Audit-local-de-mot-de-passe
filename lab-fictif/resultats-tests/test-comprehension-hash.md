# Test sur la compréhension du hachage
Tous les tests effectués ont été fait à l'aide des mots de passe fictifs présents dans le fichier mot-de-passe-test.txt
## Test 1 : comparaison du hachage entre MD5 et SHA2-256

### azerty
- MD5 : ab4f63f9ac65152575886860dde480a1
- SHA2-256 : f2d81a260dea8a100dd517984e53c56a7523d96942a834b9cdc249bd4e8c7aa9
- MD5 (une fois encore) : ab4f63f9ac65152575886860dde480a1
- SHA2-256 (une fois encore) : f2d81a260dea8a100dd517984e53c56a7523d96942a834b9cdc249bd4e8c7aa9

### Soleil2026!
- MD5 : 5026426bc02238de54cf2c07d9a8bc14
- SHA2-256 : abacf2faad9eb504a3e68f526410ba70226e2e444f3d804902d3a77cae28037a
- MD5 (une fois encore) : 5026426bc02238de54cf2c07d9a8bc14
- SHA2-256 (une fois encore) : abacf2faad9eb504a3e68f526410ba70226e2e444f3d804902d3a77cae28037a

On remarque les empreintes d'un même mot de passe ne varient pas avec les méthodes MD5 et SHA2-256 donc si on connaît une empreinte on peut alors retrouver le mot de passe.

## Test 2 : effet "avalanche"
Il s'agit de changer un élément d'un mot de passe pour voir l'impact
### P@ssw0rd
- MD5 : 161ebd7d45089b3446ee4e0d86dbcf92
- SHA2-256 : b03ddf3ca2e714a6548e7495e2a03f5e824eaac9837cd7f159c67b90fb4b7342

### p@ssw0rd
- MD5 : 0f359740bd1cda994f8b55330c86d845
- SHA2-256 : 8b470657c6537b0d39aa6c9741fadfc112c4d12fd5e23e25715ce32e0d6a27b4

On peut constater que juste avec un petit changement l'empreinte change du tout au tout ce qui montre l'effet avalanche car un changement bouleverse tout.

## Test 3 : Test du hachage lent avec Bcrypt

### Lome2026

- Bcrypt 1 : \$2a\$10\$uWt4ZLdE5YPKlTIjIROEze5lichMnRSIlZA17z25JM7DmGMpBIxfW
- Bcrypt 2 : \$2a\$10\$2jZRQx/dxyJHHAYFiY/R5uZ4iOXQw5UYlaUnREZNSY3aWiwYNoXFS
- Bcrypt 3 : \$2a\$10\$Kjg8jAWxaaFqC8Bf/LVNnu3.0Ex4N0./YU4o69CNoZyrV0/AWjswm

On remarque que le hachage avec Bcrypt est plus lent et aussi qu'il diffère à chaque fois. Donc il rend plus difficle l'accès au mot de passe à un attaquant

## Test 4 : comparaison entre hachage et encodage

### Bienvenue123
- Hachage :
  - Bcrypt : \$2a\$10\$Wjzt3gke5ki9H8VFww6rKuz6mUtjaZbcd8AK8tghEiONYPjSbxdvu

- Encodage :
  - To Base64 : QmllbnZlbnVlMTIz

En utilisant From Base64 sur "QmllbnZlbnVlMTIz", on retrouve "Bienvenue123"

On remarque qu'avec l'encodage on peut partir de la réponse pour retrouver le ùot de passe originel. Donc si un attaquant connais le moyen par lequel le mot de passe a été encodé il peut facilement retrouver le mot de passe alors que avec le hashing il n'y a pas de chemin retour ce qui sécurise plus les données d'une personne.