# nrich-core-api

[![Maven Central](https://img.shields.io/maven-central/v/net.croz.nrich/nrich-core-api?color=blue)](https://central.sonatype.com/artifact/net.croz.nrich/nrich-core-api)

## Overview

Contains classes that are used across other nrich modules but can also be used independently of nrich.
Two classes are provided: a custom exception `EntityNotFoundException` that can be used inside projects to indicate that an entity was not found, and `ExceptionWithArguments` interface
that provides a way for adding arguments for exception message resolving from `MessageSource` inside `NotificationErrorHandlingRestControllerAdvice`.
