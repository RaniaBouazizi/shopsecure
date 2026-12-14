# ShopSecure

Chaîne DevSecOps pour une plateforme e-commerce en microservices.

## Objectif
Quand les développeurs modifient le code souvent, une faille peut arriver en production.
ShopSecure est une chaîne DevSecOps qui vérifie automatiquement chaque modification du code :
secrets, qualité du code, librairies, images Docker et attaques web.
Si une faille critique est détectée, le déploiement est bloqué et un ticket Jira est créé.
Sinon, l'application est déployée automatiquement sur Kubernetes.

## Technologies prévues
- Java, Spring Boot
- Docker, Docker Compose
- Jenkins
- SonarQube, Gitleaks, OWASP Dependency-Check, Trivy, OWASP ZAP
- Kubernetes, Helm
- Terraform, Checkov, Ansible (AWS)
- Wazuh, ELK

## Architecture
À venir.

## Avancement
- [x] Étape 0 : initialisation du dépôt
- [ ] Étape 1 : product-service
- [ ] Étape 2 : order-service
- [ ] Étape 3 : tests
- [ ] Étape 4 : Docker
- [ ] Étape 5 : Jenkins
- [ ] Étape 6 : SonarQube
- [ ] Étape 7 : sécurité du pipeline
- [ ] Étape 8 : Kubernetes et Helm
- [ ] Étape 9 : Terraform, Checkov et Ansible
- [ ] Étape 10 : Wazuh et ELK
