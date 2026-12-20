# Week 7 AWS Elastic Beanstalk Deployment Evidence

Fill out every field below after deploying `calculator-webservice` (`target/calculator-webservice-1.0.0.jar`) to **AWS Elastic Beanstalk (Corretto 21 on Amazon Linux 2023)** and terminating the environment.

- **Student Name:** Nirdesh Neupane
- **Student ID:** 77576131
- **AWS Region:** ap-southeast-2
- **Elastic Beanstalk URL:** http://java-calc-nirdesh-env.eba-dmnm83kw.ap-southeast-2.elasticbeanstalk.com
- **Info Endpoint Tested (`/api/info`):** http://java-calc-nirdesh-env.eba-dmnm83kw.ap-southeast-2.elasticbeanstalk.com/api/info -> HTTP 200 `{"service":"calculator-webservice","student":"Nirdesh Neupane"}`
- **Cleanup Confirmed (EB Environment Terminated):** Yes (environment `java-calc-nirdesh-env` terminated, application `java-calc-nirdesh` deleted, and S3 JAR removed)

## Reflection & Observations
1. AWS Elastic Beanstalk's Java SE / Corretto 21 platform configures its Nginx reverse proxy to forward incoming traffic on port 80 to port `5000` by default (or the port specified in the `PORT` environment variable). Setting `server.port=${PORT:5000}` ensures Spring Boot binds to Elastic Beanstalk's injected `PORT` when provided and falls back to `5000` both locally and on default EB configurations.
2. Output of `java -cp calculator-client/src CalculatorClient` calling `http://java-calc-nirdesh-env.eba-dmnm83kw.ap-southeast-2.elasticbeanstalk.com` with inputs `20` and `4`:
   ```text
   Calling http://java-calc-nirdesh-env.eba-dmnm83kw.ap-southeast-2.elasticbeanstalk.com ...
   ADD [200] -> {"a":20.0,"b":4.0,"result":24.0,"operation":"add"}
   SUBTRACT [200] -> {"a":20.0,"b":4.0,"result":16.0,"operation":"subtract"}
   MULTIPLY [200] -> {"a":20.0,"b":4.0,"result":80.0,"operation":"multiply"}
   DIVIDE [200] -> {"a":20.0,"b":4.0,"result":5.0,"operation":"divide"}
   ```
   Additionally, `GET /` returned `HTTP 200 {"service":"ccd-week7-calculator","status":"ok"}`, `GET /api/info` returned `HTTP 200 {"service":"calculator-webservice","student":"Nirdesh Neupane"}`, and `GET /api/divide?a=20&b=0` returned `HTTP 400 {"error":"Cannot divide by zero"}`.
3. Compared to SOAP/WSDL (Weeks 4 & 6), REST/JSON payloads are much smaller and easier to read because they omit XML envelopes, namespaces, and verbose type wrappers. On the client side, SOAP relied on strict WSDL contracts and `BasicHttpBinding`/`ChannelFactory`, whereas REST works directly with standard HTTP clients (such as Java 21's built-in `HttpClient`, `curl`, Postman, or any browser) with no code generation required.
4. On the Windows host, Maven was not installed and the local JDK was Java 17, so packaging and testing ran inside the course Docker container (`alkimi/ccd-course:week1`, which includes OpenJDK 21 and Maven 3.8.7) using a mounted host `.m2` cache. Elastic Beanstalk automatically generated a `Procfile` and deployed `calculator-webservice-1.0.0.jar` cleanly, reaching `Health: Green (Ok)` in about 2 minutes using the existing `aws-elasticbeanstalk-ec2-role` and `aws-elasticbeanstalk-service-role` IAM roles.
5. Terminating unused Elastic Beanstalk environments immediately after verification stops ongoing EC2 instance, EBS storage, and network hours from accumulating—preserving Free Tier / credit limits, preventing unexpected bills, and reducing unused public attack surface.
