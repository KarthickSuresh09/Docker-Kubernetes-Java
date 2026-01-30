FROM eclipse-temurin:8-jre
ADD target/productcatalogue-0.0.1-SNAPSHOT.jar app.jar
ADD product-catalogue.yml app-config.yml
EXPOSE 8082
ENTRYPOINT ["java","-jar","app.jar","server","app-config.yml"]
