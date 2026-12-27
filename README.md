# Cloud Portfolio – Alain Appart

> Junior Cloud / Systems Engineer | AWS | Linux | Tanger, Maroc

**Statut : projet arrêté.** L'instance EC2 a été coupée à la fin de l'offre gratuite AWS, pour éviter des frais. Le site n'est donc plus en ligne ; la configuration et la démarche sont documentées ci-dessous.

![Le site quand il était en ligne](images/site-en-ligne.jpg)

*Capture du site quand il était en ligne (février 2026), avec le compteur de visites alimenté par Lambda et DynamoDB.*

---

## Architecture du projet

```
Navigateur
   │  HTTP (port 80)
   ▼
EC2 Amazon Linux 2023 + Apache ──► page HTML / CSS / JavaScript
   │
   │  fetch() en HTTPS
   ▼
Lambda Function URL (Python 3.12) ──► DynamoDB (table portfolio-visits)
```

Le visiteur charge la page servie par Apache sur EC2 ; le JavaScript appelle la fonction Lambda, qui incrémente le compteur de visites stocké dans DynamoDB et renvoie la nouvelle valeur.

---

## Services AWS utilisés

| Service | Rôle |
|---|---|
| EC2 (Amazon Linux 2023) | VM Linux dans le cloud, héberge le site via Apache |
| Apache (httpd) | Serveur web qui sert les fichiers HTML |
| AWS Lambda (Python 3.12) | Fonction serverless – incrémente le compteur de visites |
| DynamoDB | Base de données NoSQL – stocke le compteur |
| Function URL | URL HTTPS publique exposant la Lambda |
| IAM | Gestion des permissions Lambda → DynamoDB |
| Security Groups | Contrôle des accès réseau (ports SSH/HTTP) |

---

## Ce que j'ai fait

- Déploiement d'une instance EC2 Amazon Linux 2023 sur AWS (région eu-west-3 Paris)
- Configuration d'un Security Group (ports 22 et 80)
- Connexion SSH depuis Windows 11 (PowerShell + clé .pem)
- Installation et configuration d'un serveur web Apache
- Création d'une table DynamoDB `portfolio-visits`
- Développement d'une fonction Lambda Python avec gestion CORS
- Exposition de la Lambda via une Function URL HTTPS
- Intégration du compteur de visites en JavaScript (fetch API)
- Configuration d'une alerte de facturation AWS à 1$

---

## Compétences démontrées

- Administration Linux (Amazon Linux 2023)
- Gestion des services systemd (Apache)
- Architecture serverless AWS (Lambda + DynamoDB + Function URL)
- Débogage CORS (headers HTTP, conflits multi-sources)
- Sécurité AWS (IAM roles, Security Groups, permissions)
- HTML/CSS/JavaScript (fetch API, DOM manipulation)

---

## Roadmap

- [ ] Nom de domaine + HTTPS (Let's Encrypt / ACM)
- [ ] Infrastructure as Code (Terraform)
- [ ] CI/CD pipeline (GitHub Actions)
- [ ] Certifications AWS (Cloud Practitioner → Solutions Architect)

---

*Projet réalisé en autonomie avec assistance IA pour accélérer l'apprentissage des services AWS.*
