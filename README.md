# Déploiement d'une Application Spring Boot sur Kubernetes

Application Cloud Microservice Platform démontrant le déploiement professionnel sur Kubernetes avec ConfigMap, Security et APIs RESTful.

## Technologies

- **Spring Boot 3.2.0**
- **Java 17**
- **Kubernetes**
- **Docker**
- **MySQL**
- **Spring Security**
- **Spring Data JPA**

## Prérequis

- Java 17+
- Maven 3.6+
- Docker
- Kubernetes (minikube, k3s, ou cluster cloud)
- kubectl

## Build de l'Application

### 1. Compiler le projet

```bash
mvn clean package
```

### 2. Construire l'image Docker

```bash
docker build -t cloud-microservice-platform:2.0.0 .
```

## Déploiement Local (Docker Compose)

```bash
docker-compose up -d
```

Accès : `http://localhost:8081`

## Déploiement Kubernetes

### 1. Créer le Namespace

```bash
kubectl apply -f k8s-namespace.yaml
```

### 2. Créer le ConfigMap

```bash
kubectl apply -f k8s-configmap.yaml
```

### 3. Déployer l'Application

```bash
kubectl apply -f k8s-deployment.yaml
```

### 4. Créer le Service

```bash
kubectl apply -f k8s-service.yaml
```

### 5. Vérifier le Déploiement

```bash
kubectl get pods -n cloud-platform
kubectl get services -n cloud-platform
kubectl logs -f <pod-name> -n cloud-platform
```

## Configuration

### ConfigMap

Le ConfigMap `k8s-configmap.yaml` contient :
- Message d'accueil personnalisé
- Variables d'environnement
- Configuration applicative

### Variables d'Environnement

- `APP_MESSAGE` - Message d'accueil
- `SPRING_PROFILES_ACTIVE` - Profil actif (dev/prod)

## Endpoints API

### Health Check

```bash
GET /actuator/health
```

### API Principale

```bash
GET /
```

## Sécurité

L'application inclut Spring Security avec :
- Configuration de base
- Authentication
- Authorization

## Scaling

Scaler l'application :

```bash
kubectl scale deployment cloud-app --replicas=3 -n cloud-platform
```

## Monitoring

Vérifier les logs :

```bash
kubectl logs -f deployment/cloud-app -n cloud-platform
```

## Nettoyage

Supprimer le déploiement :

```bash
kubectl delete -f k8s-service.yaml
kubectl delete -f k8s-deployment.yaml
kubectl delete -f k8s-configmap.yaml
kubectl delete -f k8s-namespace.yaml
```

## Structure des Manifestes

- `k8s-namespace.yaml` - Namespace Kubernetes
- `k8s-configmap.yaml` - Configuration applicative
- `k8s-deployment.yaml` - Déploiement de l'application
- `k8s-service.yaml` - Exposition du service

## Auteur

**MECHACH MAROUANE**
