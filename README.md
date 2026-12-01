# MyBank Configuration

This repository contains property files for the MyBank account, cards, and loans services. Each service has a base configuration and separate QA and production configurations.

## Configuration files

| Service | Base | QA | Production |
| --- | --- | --- | --- |
| Account | `account.properties` | `account-qa.properties` | `account-prod.properties` |
| Cards | `cards.properties` | `cards-qa.properties` | `cards-prod.properties` |
| Loans | `loans.properties` | `loans-qa.properties` | `loans-prod.properties` |

The naming convention is `<service>.properties` for the base configuration and `<service>-<profile>.properties` for environment-specific settings. The files contain build metadata and service message/contact properties; the loans QA and production files also define application, server, logging, datasource, and JPA settings.

Use the configuration file that matches the service and environment when configuring its consuming application. How these files are selected or loaded depends on that application's configuration setup; this repository does not prescribe a deployment mechanism.

## Loans configuration note

The current loans QA and production files both configure an in-memory H2 database and enable the H2 web console. They also contain `admin` database credentials. Review these settings before production use: disable the console where it is not needed and use environment-appropriate, secret-managed credentials rather than committing real secrets to this repository.