# OmniTrust ILM – Technický záznam zprovoznění a úprav

Zadání:
  „Spusťte platformu ILM a proveďte na ní drobné úpravy.“

Účel dokumentu:
  Strukturovaný záznam výchozího stavu, technických rozhodnutí, časové
  náročnosti a referenčních postupů při lokálním zprovoznění a úpravách
  platformy OmniTrust ILM. Formátováno na šířku ~80 znaků pro čitelnost
  v terminálu, editoru i Markdown rendereru.

--------------------------------------------------------------------------------
1. VÝCHOZÍ STAV PROSTŘEDÍ (BASELINE)
--------------------------------------------------------------------------------

- Hardware & OS:
    macOS na Apple Silicon (M1, arm64 / aarch64).
- Java & Build nástroje:
    SDKMAN s výchozím JDK 25 (25.0.3-tem), Apache Maven 3.9.16,
    Node v24.18.0 / npm 11.16.0 / pnpm 12.18.0 (Volta).
- IDE:
    IntelliJ IDEA (JetBrains All Products Pack) pro vývoj a debugging
    backendových služeb.
- Docker:
    Nainstalované Docker CLI (29.10.0) a Docker Compose (v5.8.0) bez
    lokálního Docker runtimu. Globální proměnné prostředí (`DOCKER_HOST`,
    `DOCKER_TLS_VERIFY`, `DOCKER_CERT_PATH`) směřovaly na vzdálený Docker
    daemon na x86/i386 NASu (z důvodu shody cílové architektury u jiných
    projektů).
- Výchozí repozitáře:
    V `~/repos/ilm/` byly z dřívější analýzy k dispozici read-only klony
    repozitářů `core`, `documentation` a `ilm` z lokálního Git mirroru.

--------------------------------------------------------------------------------
2. KLÍČOVÁ TECHNICKÁ ROZHODNUTÍ
--------------------------------------------------------------------------------

2.1 Lokální Docker runtime: OrbStack místo vzdáleného daemonu / Colimy
  - Omezení vzdáleného Docker daemonu pro ILM:
      * Konfigurace v `development-environment` (`ilm-compose.yml`,
        `postgres-compose.yml`) využívá lokální bind mounts (`./data/postgres`,
        `./rabbitmq/definitions.json`, `./secrets/trusted_certificates.pem`),
        které vyžadují lokální filesystém hosta.
      * Integrační testy v `core` (`*ITest.java`) využívají Testcontainers
        a předpokládají dostupnost lokálního Docker socketu.
  - Důvody volby OrbStack (`brew install --cask orbstack`):
      * Nízká konfigurační režie, rychlý start a dynamická správa paměti.
      * Zvolen pouze režim Docker (lokální Kubernetes ponecháno vypnuté kvůli
        nižší paměťové náročnosti).
  - Izolace proměnných prostředí a Testcontainers socket:
      Vzhledem ke globálně exportovaným proměnným `DOCKER_HOST`,
      `DOCKER_TLS_VERIFY` a `DOCKER_CERT_PATH` jsou lokální Compose příkazy
      spouštěny s jejich odnastavením a explicitním `--context orbstack`.
      Pro běh Testcontainers bez globálního `/var/run/docker.sock` symlinku se
      předává uživatelský socket OrbStacku:
        DOCKER_HOST="unix://$HOME/.orbstack/run/docker.sock"
        TESTCONTAINERS_DOCKER_SOCKET_OVERRIDE="/var/run/docker.sock"

2.2 Strategie správy Git repozitářů (Fork + upstream vs. přímý klon)
  - Repozitáře určené k úpravám (`core`, `fe-administrator`):
      * Vytvořeny veřejné GitHub forky pod účtem `ktollinger-ilm/*`
        (`origin` přes SSH) a doplněn remote `upstream` na oficiální
        `https://github.com/OmniTrustILM/<repo>.git`.
      * Umožňuje vyvíjet v čisté feature větvi nad aktuálním `upstream/main`
        a snadno sdílet změny formou Pull Requestu nebo compare linku pro
        code review.
  - Podpůrné repozitáře (`development-environment`, `auth`,
    `auth-opa-policies`, `scheduler`):
      * Naklonovány přímo z `https://github.com/OmniTrustILM/<repo>.git` do
        `~/repos/ilm/<repo>`, aby byly verze DB migrací, OPA politik
        a RabbitMQ topologie synchronizované s aktuální verzí `core`.

2.3 Režim spuštění ILM stacku (`database` + `core-dev`)
  - Místo kontejnerizované verze `core` (profil `core`) byl zvolen vývojový
    profil `database` + `core-dev`:
      * V Dockeru (OrbStack) běží 6 podpůrných služeb:
          postgres (:2345), rabbitmq (:5672, UI :15672), auth (:8100),
          opa-bundles (:8101), opa (:8181), scheduler (:8102).
      * Služba `core` běží lokálně na hostu pod JDK 21 (port :8080), což
        zajišťuje rychlý vývojový cyklus (úprava -> test -> restart / debug).
      * Admin UI (`fe-administrator`) běží lokálně přes Vite na portu :5173
        a proxuje `/api` na `http://localhost:8080` s vývojovým hlavičkovým
        certifikátem `ssl-client-cert` (lokální gitignored `src/setupProxy.js`).

2.4 Sjednocení verze JDK na Java 21
  - `core/pom.xml` definuje `<java.version>21</java.version>` (Spring Boot 4.1).
  - Přes SDKMAN byla nainstalována a jako výchozí nastavena distribuce
    Eclipse Temurin JDK 21 (`21.0.13.1+2-tem`).

2.5 Výběr a architektonický návrh úpravy (`OmniTrustILM/core#2930`)
  - Namísto umělé ukázkové změny byla zvolena reálná otevřená a nepřiřazená
    chyba v modulu Signing:
      `core#2930` – „Signing - Signing Profiles - Signing: a certificate past
      its validity window still signs“.
  - Podstata problému:
      `StaticKeyManagedSigningCertificateValidator` kontroloval přes
      `CertificateEligibilityUtil` pouze uložený `validationStatus` (`VALID`
      nebo `EXPIRING`). Pokud periodická validace na RA profilu ještě
      neproběhla nebo je vypnutá, certifikát po `notAfter` (nebo před
      `notBefore`) nadále podepisoval v raw signing, content signing
      i timestampingu.
  - Architektonické řešení:
      * Kontrola okna platnosti `[notBefore, notAfter]` (inkluzivně dle
        RFC 5280 §4.1.2.5) byla doplněna přímo do sdílené brány
        `StaticKeyManagedSigningCertificateValidator` proti injektovanému
        `ClockSource` a parsovanému listovému `X509Certificate` z
        `ResolvedStaticKeyManagedSigning#chain()`.
      * Zůstala zachována čistota `SigningCertificate` snapshotu i ekvivalence
        in-memory a SQL predikátů v `CertificateEligibilityUtil`
        (`SigningCertificateParityITest`).
      * Odmítnutí proběhne před jakýmkoliv voláním klíče/konektoru se stavem
        `SigningEngineFailure.MISCONFIGURED`, zalogováním názvu profilu a okna
        platnosti na úrovni `WARN` a bezpečnou pevnou klientskou zprávou bez
        úniku interních detailů.
      * Testy dodržují interní konvence repozitáře (`.claude/rules/test-style.md`
        a `ContextSignatureGuardTest.BASELINE = 64` bez vytváření nového Spring
        test kontextu).

--------------------------------------------------------------------------------
3. ČASOVÁ OSA A PRŮBĚH REALIZACE
--------------------------------------------------------------------------------

### Fáze 1 – Analýza prostředí a lokální spuštění ILM stacku (2026-12-02)

- 10:25 | Inventura prostředí a analýza dokumentace
    Prostudován návod `development-environment.md` a ověřeny lokální
    prerekvizity. Identifikována potřeba lokálního Docker runtimu, přepnutí
    na JDK 21 a doplnění podpůrných repozitářů.

- 11:34–11:39 | Návrh architektury lokálního prostředí a Git workflow
    Zvolen OrbStack a rozdělení repozitářů na forky (`origin` + `upstream`)
    a přímé upstream klony pro podpůrné služby.

- 12:02–12:27 | Příprava nástrojů a repozitářů
    Instalace JDK 21 (výchozí v SDKMAN), instalace OrbStacku, vytvoření forků
    (`core`, `fe-administrator`), klonování podpůrných repozitářů
    (`development-environment`, `auth`, `auth-opa-policies`, `scheduler`)
    a nastavení `upstream` remotes.

- 12:36–12:38 | Inicializace OrbStacku (režim Docker)
    Ověřena funkčnost Docker daemonu pod contextem `orbstack`
    (Server 29.8.2, `linux/arm64`).

- 12:38–12:42 | Konfigurace `.env` a spuštění profilů `database` + `core-dev`
    Vytvořen soubor `development-environment/.env` s cestou
    `ILM_SOURCES_BASE_DIR` a lokální DB konfigurací (`DB_HOST_PORT=2345`).
    První build a start všech 6 kontejnerů trval ~3 minuty, všechny služby
    přešly do stavu `healthy`.

- 12:42–12:47 | První Maven kompilace `core` (`mvn test-compile`)
    Trvání 3 min 45 s včetně stažení závislostí (`com.otilm:dependencies`
    2.20.0 a `com.otilm:interfaces` 2.21.0-SNAPSHOT z veřejných Maven
    repozitářů bez nutnosti autentizace vůči GitHub Packages). Úspěšně
    zkompilováno 1 905 tříd (`release 21`).

- 12:47–12:49 | Spuštění `core`, bootstrap Super Administrátora a ověření API
    Lokální spuštění přes `mvn spring-boot:run` (s `--enable-native-access=
    ALL-UNNAMED`) na portu :8080, provedení Flyway migrací a synchronizace
    45 zdrojů / 95 akcí do služby `auth`. Pomocí `bootstrap-first-admin.sh`
    zaregistrován účet `adminadmin` (`superadmin`). Ověřeno volání
    `GET /api/v1/auth/profile` s `ssl-client-cert` -> HTTP 200 včetně
    vyhodnocených OPA oprávnění.

- 13:07–13:09 | Zprovoznění Admin UI (`fe-administrator`)
    Vytvořen lokální (gitignored) `fe-administrator/src/setupProxy.js`
    směrovaný na `http://localhost:8080`. Instalace závislostí přes `npm ci`
    (605 balíčků, 16 s) a spuštění Vite dev serveru na `http://localhost:5173/`
    (1,3 s). Ověřena dostupnost UI (`GET /` -> HTTP 200) i API proxy
    (`GET /api/v1/auth/profile` -> profil `adminadmin`).

Časová náročnost Fáze 1:
  Přibližně 1,5–2 hodiny čistého času včetně analýzy dokumentace, instalace
  nástrojů, nastavení repozitářů, prvního buildu Docker imagí a Maven
  závislostí až po ověřený end-to-end běh včetně Admin UI.

### Fáze 2 – Analýza, implementace a ověření opravy `core#2930` (2026-12-02)

- 19:46–20:02 | Průzkum otevřených GitHub issues a nedávných PR v `core`
    Zanalyzovány otevřené issues a PR v `OmniTrustILM/core`, odfiltrovány
    přiřazené úkoly a vybrána nepřiřazená chyba `core#2930` v modulu Signing.

- 20:02–20:18 | Detailní analýza signing enginů a návrh řešení
    Prostudovány všechny tři signing enginy (`ManagedRawSigningEngine`,
    `ManagedContentSigningEngine`, `ManagedTimestampEngine`), `ClockSource`,
    ArchUnit pravidla (`SigningEngineIsolationArchTest`,
    `ContextSignatureGuardTest`) a standardy testů (`test-style.md`).
    Zpracován a schválen implementační plán.

- 20:27–20:38 | Implementace opravy a doplnění unit i integračních testů
    * Upravena třída `StaticKeyManagedSigningCertificateValidator` (kontrola
      `[notBefore, notAfter]` vůči `ClockSource#wallTimeInstant()`).
    * Doplněny unit testy v `StaticKeyManagedSigningCertificateValidatorTest`
      (včetně hraničních okamžiků `notBefore` / `notAfter` dle RFC 5280)
      a v `ManagedContentSigningEngineTest`.
    * Doplněny end-to-end integrační testy nad PostgreSQL a WireMockem
      v `RawSigningEngineITest` a `TsaServiceImplITest`.

- 20:39–20:55 | Formátování, statická analýza, testy a kontrola coverage
    * `mvn spotless:check checkstyle:check` -> 0 porušení pravidel.
    * Unit testy + všechny ArchUnit testy (185 testů) -> 100 % úspěšnost,
      `ContextSignatureGuardTest.BASELINE` zůstává na hodnotě 64.
    * JaCoCo coverage na všech přidaných řádcích a větvích v upraveném
      validátoru -> 100,0 % (dle kombinované metriky řádků a větví).
    * Testcontainers integrační testy (`RawSigningEngineITest`,
      `TsaServiceImplITest`, `SigningCertificateParityITest`, 62 testů) ->
      100 % úspěšnost.

Časová náročnost Fáze 2:
  Přibližně 1 hodina čistého času od výběru issue přes architektonickou
  analýzu a implementaci až po kompletní sadu unit, ArchUnit a Testcontainers
  integračních testů.

--------------------------------------------------------------------------------
4. REFERENČNÍ PŘÍKAZY PRO OPAKOVANÉ SPUŠTĚNÍ A OVĚŘENÍ
--------------------------------------------------------------------------------

4.1 Start podpůrného stacku (OrbStack)
```bash
env -u DOCKER_HOST -u DOCKER_TLS_VERIFY -u DOCKER_CERT_PATH \
  docker --context orbstack compose \
  --project-directory ~/repos/ilm/development-environment \
  -f ~/repos/ilm/development-environment/ilm-compose.yml \
  -f ~/repos/ilm/development-environment/postgres-compose.yml \
  --profile database --profile core-dev up -d
```

4.2 Lokální spuštění `core` (CLI nebo IntelliJ IDEA Run Configuration)
```bash
JDBC_URL="jdbc:postgresql://localhost:2345/ilm?sslmode=disable" \
JDBC_USERNAME="ilmuser" \
JDBC_PASSWORD="<DB_PASSWORD>" \
OPA_BASE_URL="http://localhost:8181" \
AUTH_SERVICE_BASE_URL="http://localhost:8100" \
SCHEDULER_BASE_URL="http://localhost:8102" \
BROKER_URL="amqp://localhost:5672" \
BROKER_USERNAME="guest" \
BROKER_PASSWORD="guest" \
BROKER_VIRTUAL_HOST="" \
HEADER_ENABLED="true" \
TS_PATH="classpath:trustStore.jks" \
TS_PASSWORD="changeit" \
PLATFORM_LOG_LEVEL="INFO" \
mvn -f ~/repos/ilm/core/pom.xml spring-boot:run \
  -Dspring-boot.run.jvmArguments="--enable-native-access=ALL-UNNAMED"
```

4.3 Bootstrap prvního Super Administrátora (jednorázově nad čistou DB)
```bash
~/repos/ilm/development-environment/scripts/bootstrap-first-admin.sh
```

4.4 Spuštění Admin UI (`fe-administrator`)
```bash
npm --prefix ~/repos/ilm/fe-administrator run start
# UI běží na http://localhost:5173/ (proxy /api -> http://localhost:8080)
```

4.5 Ověření formátování, unit/ArchUnit testů a Testcontainers integračních testů
```bash
mvn -f ~/repos/ilm/core/pom.xml -B -ntp spotless:check checkstyle:check

mvn -f ~/repos/ilm/core/pom.xml -B -ntp test \
  -Dtest="StaticKeyManagedSigningCertificateValidatorTest,ManagedContentSigningEngineTest,*ArchTest,ContextSignatureGuardTest"

env -u DOCKER_TLS_VERIFY -u DOCKER_CERT_PATH \
  DOCKER_HOST="unix://$HOME/.orbstack/run/docker.sock" \
  TESTCONTAINERS_DOCKER_SOCKET_OVERRIDE="/var/run/docker.sock" \
  mvn -f ~/repos/ilm/core/pom.xml -B -ntp test \
  -Dtest="RawSigningEngineITest,TsaServiceImplITest,SigningCertificateParityITest"
```
