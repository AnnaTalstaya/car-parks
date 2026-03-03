# 🚗 Car Parks

**🎯 Goal**\
Find closest car parks to current location

**📦 Provided data for task**
* 🗺️ [All car parks in Poitiers](https://data.grandpoitiers.fr/api/records/1.0/search/?dataset=mobilite-parkings-grand-poitiers-donnees-metiers&rows=1000&facet=nom_du_parking&facet=zone_tarifaire&facet=statut2&facet=statut3)
* 🅿️ [Car parks with indication of capacity and free places in Poitiers](https://data.grandpoitiers.fr/api/records/1.0/search/?dataset=mobilites-stationnement-des-parkings-en-temps-reel&facet=nom)

**⏱️ Time spent per task:**\
about 41 hours

**🔮 Things that could be added, but were not due to lack of time:**
1. 🧪 Testing
2. 🐳 Dockerfile

**📝 Description of solution:**
1. 🗄️ As we can expect lots of queries for finding car parks, I've decided to create a database for storing car park information, because retrieving data from there will be faster than fetching data every time by URL from another service
2. 🍃 Used database is **MongoDB** as it has built-in functionality for finding closest points to a specified location, allowing search to be performed faster and more efficiently
3. 🔄 I've added different synchronization policies (`STATIC`, `EVERY_1_MINUTE`). This allows some data to be fetched only once and some once per minute
4. ⏰ Why `EVERY_1_MINUTE`? Because the provided dataset of car parks, showing free places, is updated every one minute
5. 🌍 To allow the logic to work not only for Poitiers datasets, but also for other cities and datasets, a **citi-loader.yml** file is created for field mapping and specification of desired datasets to be used
6. 🔗 The 2 provided car park datasets can only be joined by **name**, as they don't have any intersecting IDs. In general it's not a good practice to join by name, but here we have no other choice

**🛠️ Stack:**\
☕ Java 17, 🌱 Spring Boot, 🍃 MongoDB, 🔨 Maven, 🔧 Lombok, 📖 Swagger, 🐳 Docker, 🐙 Git

**📖 Swagger**\
http://localhost:8080/swagger-ui/index.html

**🐳 To build an image**\
Run from car-parks project:\
`docker build -t car-parks -f ./src/main/docker/Dockerfile .`
