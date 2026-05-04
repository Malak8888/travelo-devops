# ================================
# STAGE 1 : BUILD
# ================================
FROM maven:3.9-eclipse-temurin-21 AS builder

WORKDIR /app

# Copier uniquement pom.xml pour optimiser le cache Docker
COPY pom.xml .
RUN mvn dependency:go-offline -B

# Copier le code source
COPY src ./src

# Build de l’application
RUN mvn clean package -DskipTests -B


# ================================
# STAGE 2 : RUNTIME
# ================================
FROM eclipse-temurin:26-jre

# Créer utilisateur non-root (sécurité)
RUN useradd -m appuser

WORKDIR /app

# Copier uniquement le JAR (léger)
COPY --from=builder /app/target/*.jar app.jar

# Permissions sécurisées
RUN chown appuser:appuser app.jar

# Passer en utilisateur non-root
USER appuser

# Port exposé
EXPOSE 8080

# Healthcheck (Spring Boot Actuator)
HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
  CMD wget -qO- http://localhost:8080/actuator/health || exit 1

# Lancement de l’application
ENTRYPOINT ["java", "-jar", "app.jar"]