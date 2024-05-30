- [x] Organization Name ("Organization") and, if applicable, URL:<br/>
  Eclipse Foundation
- [x] Product Name, Version and download URL (if applicable):<br/>
  *   [Soteria 4.0.0](https://github.com/eclipse-ee4j/soteria/releases/download/4.0.0-RELEASE/soteria-4.0.0.jar)
  * [Eclipse Glassfish 8.0.0-M6](https://repo1.maven.org/maven2/org/glassfish/main/distributions/glassfish/8.0.0-M6/glassfish-8.0.0-M6.zip) (JDK 21)
   * [Eclipse Glassfish 8.0.0-JDK-17-M6](https://repo1.maven.org/maven2/org/glassfish/main/distributions/glassfish/8.0.0-JDK17-M6/glassfish-8.0.0-JDK17-M6.zip) (JDK 17)
- [x] Specification Name, Version and download URL:<br/>
  [Jakarta Security, 4.0](https://jakarta.ee/specifications/security/4.0/)
- [x] TCK Version, digital SHA-256 fingerprint and download URL:<br/>
  [Jakarta Security TCK 4.0](https://www.eclipse.org/downloads/download.php?file=/security/jakartaee11/staged/eftl/jakarta-security-tck-4.0.0.zip), SHA-256: `e21a3d8251bf954c99a3f9a5f71911696509a1ed40c23673760785a3b88e4172`
- [x] Public URL of TCK Results Summary:<br/>
  https://github.com/eclipse-ee4j/soteria/wiki/Jakarta-Security-4.0-TCK-Soteria-Results
- [x] Any Additional Specification Certification Requirements:<br/>
  None
- [x] Java runtime used to run the implementation:<br/>
  * openjdk version "21.0.2" 2024-01-16 OpenJDK Runtime Environment (build 21.0.2+13-58) OpenJDK 64-Bit Server VM (build 21.0.2+13-58, mixed mode, sharing)
  * openjdk version "17.0.2" 2022-01-18 OpenJDK Runtime Environment (build 17.0.2+8-86) OpenJDK 64-Bit Server VM (build 17.0.2+8-86, mixed mode, sharing)
- [x] Summary of the information for the certification environment, operating system, cloud, ...:<br/>
  Debian GNU/Linux 10 (buster)
- [x] By checking this box I acknowledge that the Organization I represent accepts the terms of the [EFTL](https://www.eclipse.org/legal/tck.php).
- [x] By checking this box I attest that all TCK requirements have been met, including any compatibility rules.

## Results

### JDK 21

```
SHA256_IMPL=a22c2cadfc49307424d0f87da3f9916b23e066a1344f9bfda3de7820929b5af6
IMPL_download=https://jakarta.oss.sonatype.org/content/repositories/staging/org/glassfish/main/distributions/glassfish/8.0.0-M6/glassfish-8.0.0-M6.zip

SHA256_TCK=e21a3d8251bf954c99a3f9a5f71911696509a1ed40c23673760785a3b88e4172
********************************************************************************
Completed running  tests.
Number of Tests Failed      = 
Number of Tests with Errors = 
********************************************************************************
JDK_VERSION=openjdk version "21.0.2" 2024-01-16 OpenJDK Runtime Environment (build 21.0.2+13-58) OpenJDK 64-Bit Server VM (build 21.0.2+13-58, mixed mode, sharing)

[INFO] Reactor Summary for Jakarta Security TCK - main 4.0.0:
[INFO] 
[INFO] Jakarta Security TCK - main ........................ SUCCESS [ 41.323 s]
[INFO] common ............................................. SUCCESS [  7.697 s]
[INFO] app-securitycontext ................................ SUCCESS [ 16.843 s]
[INFO] app-securitycontext-auth ........................... SUCCESS [ 14.371 s]
[INFO] app-securitycontext-customprincipal ................ SUCCESS [ 14.350 s]
[INFO] app-mem ............................................ SUCCESS [ 14.052 s]
[INFO] app-db ............................................. SUCCESS [ 16.260 s]
[INFO] app-ldap ........................................... SUCCESS [ 16.012 s]
[INFO] app-ldap2 .......................................... SUCCESS [ 16.133 s]
[INFO] app-ldap3 .......................................... SUCCESS [ 15.842 s]
[INFO] app-custom ......................................... SUCCESS [ 14.067 s]
[INFO] app-multiple-store ................................. SUCCESS [ 13.908 s]
[INFO] app-multiple-store-backup .......................... SUCCESS [ 14.191 s]
[INFO] app-openid ......................................... SUCCESS [ 20.721 s]
[INFO] app-openid2 ........................................ SUCCESS [01:06 min]
[INFO] app-openid3 ........................................ SUCCESS [01:01 min]
[INFO] app-mem-basic ...................................... SUCCESS [ 14.664 s]
[INFO] app-mem-basic-decorate ............................. SUCCESS [ 14.045 s]
[INFO] app-mem-form ....................................... SUCCESS [ 16.109 s]
[INFO] app-mem-customform ................................. SUCCESS [ 15.740 s]
[INFO] app-custom-session ................................. SUCCESS [ 14.527 s]
[INFO] app-custom-rememberme .............................. SUCCESS [ 18.924 s]
[INFO] app-custom-identity-store-handler .................. SUCCESS [ 16.543 s]
[INFO] app-custom-authentication-mechanism-handler ........ SUCCESS [ 13.629 s]
[INFO] app-custom-authentication-mechanism-handler2 ....... SUCCESS [ 13.888 s]
[INFO] app-jaxrs .......................................... SUCCESS [ 14.168 s]
[INFO] app-mem-policy ..................................... SUCCESS [ 13.882 s]
[INFO] app-mem-policy2 .................................... SUCCESS [ 13.969 s]
[INFO] Old Jakarta Security TCK - build ................... SUCCESS [02:00 min]
[INFO] Old Jakarta Security TCK - main .................... SUCCESS [  2.327 s]
[INFO] Old Jakarta Security TCK - run ..................... SUCCESS [04:15 min]
[INFO] Jakarta Security TCK - Signature Test .............. SUCCESS [  8.749 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
```

### JDK 17

```
SHA256_IMPL=3e8ee85bb7e6c664bc53e6c65bbb65254c806e568f84afd0ad6cf2f121eede8e
IMPL_download=https://jakarta.oss.sonatype.org/content/repositories/staging/org/glassfish/main/distributions/glassfish/8.0.0-JDK17-M6/glassfish-8.0.0-JDK17-M6.zip


SHA256_TCK=e21a3d8251bf954c99a3f9a5f71911696509a1ed40c23673760785a3b88e4172
********************************************************************************
Completed running  tests.
Number of Tests Failed      = 
Number of Tests with Errors = 
********************************************************************************
JDK_VERSION=openjdk version "17.0.2" 2022-01-18 OpenJDK Runtime Environment (build 17.0.2+8-86) OpenJDK 64-Bit Server VM (build 17.0.2+8-86, mixed mode, sharing)

[INFO] Reactor Summary for Jakarta Security TCK - main 4.0.0:
[INFO] 
[INFO] Jakarta Security TCK - main ........................ SUCCESS [ 51.479 s]
[INFO] common ............................................. SUCCESS [  9.458 s]
[INFO] app-securitycontext ................................ SUCCESS [ 17.026 s]
[INFO] app-securitycontext-auth ........................... SUCCESS [ 14.460 s]
[INFO] app-securitycontext-customprincipal ................ SUCCESS [ 14.879 s]
[INFO] app-mem ............................................ SUCCESS [ 14.540 s]
[INFO] app-db ............................................. SUCCESS [ 17.438 s]
[INFO] app-ldap ........................................... SUCCESS [ 16.434 s]
[INFO] app-ldap2 .......................................... SUCCESS [ 16.805 s]
[INFO] app-ldap3 .......................................... SUCCESS [ 16.925 s]
[INFO] app-custom ......................................... SUCCESS [ 15.053 s]
[INFO] app-multiple-store ................................. SUCCESS [ 14.499 s]
[INFO] app-multiple-store-backup .......................... SUCCESS [ 14.553 s]
[INFO] app-openid ......................................... SUCCESS [ 21.433 s]
[INFO] app-openid2 ........................................ SUCCESS [01:08 min]
[INFO] app-openid3 ........................................ SUCCESS [01:03 min]
[INFO] app-mem-basic ...................................... SUCCESS [ 15.708 s]
[INFO] app-mem-basic-decorate ............................. SUCCESS [ 14.868 s]
[INFO] app-mem-form ....................................... SUCCESS [ 16.371 s]
[INFO] app-mem-customform ................................. SUCCESS [ 15.525 s]
[INFO] app-custom-session ................................. SUCCESS [ 14.381 s]
[INFO] app-custom-rememberme .............................. SUCCESS [ 18.898 s]
[INFO] app-custom-identity-store-handler .................. SUCCESS [ 17.043 s]
[INFO] app-custom-authentication-mechanism-handler ........ SUCCESS [ 14.174 s]
[INFO] app-custom-authentication-mechanism-handler2 ....... SUCCESS [ 14.436 s]
[INFO] app-jaxrs .......................................... SUCCESS [ 14.207 s]
[INFO] app-mem-policy ..................................... SUCCESS [ 14.318 s]
[INFO] app-mem-policy2 .................................... SUCCESS [ 14.775 s]
[INFO] Old Jakarta Security TCK - build ................... SUCCESS [01:55 min]
[INFO] Old Jakarta Security TCK - main .................... SUCCESS [  2.534 s]
[INFO] Old Jakarta Security TCK - run ..................... SUCCESS [04:18 min]
[INFO] Jakarta Security TCK - Signature Test .............. SUCCESS [  8.956 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
```