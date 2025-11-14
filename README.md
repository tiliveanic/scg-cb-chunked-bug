# scg-cb-chunked-bug

Demo app for reproducing connection leak issue in Spring Cloud Gateway 
when using chunked transfer encoding with connection pooling.

To reproduce start the wiremock server:

```bash
cd wiremock-server
./startStub.sh
```

Then start the demo app:

```bash
mvn spring-boot:run
```

Then using curl send requests to the demo app:

```bash
#first one OK
curl -v http://localhost:8080/chunked/delayed

#second one OK
curl -v http://localhost:8080/chunked/delayed  

#third one fails PoolAquireTimeout - no more connections towards localhost:8090
curl -v http://localhost:8080/chunked/delayed  
```  
