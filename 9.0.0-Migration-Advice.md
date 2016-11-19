# Migration Advice 
The `HappyPath.happyAttempt` method that took an `Attempt<Happy>` parameter has been removed in release 9.0.0.

**UPDATE**: 9.1.0 Adds the method back again, but prevents usage of any `SadPath` methods on flows created in this way. So, if you don't like the migration advice here (e.g. because you want to keep the happy methods visible at the top level), carry on using `HappyPath.happyAttempt` as you were before and use version 9.1.0 rather than 9.0.0.

## Rationale
The intention of this change is to discourage usage of the library for anything other than two track flows. The old `HappyPath.happyAttempt` method made it easy to construct a `BusinessFlow` where the sad type was not yet known. The simpler way to solve one track flows is to just write a regular method and only introduce a two track solution once there is the possibility of a known sad path.

## Who is this for?
Users upgrading from version 8.x.x and below to 9.0.0

## What should I do?
If your previous usage pattern looked something like this:
```java
return HappyPath.happyAttempt(this::possibleHappyPath)
    .ifHappy().map(this::happyMapping).then(this::possibleSadPath)
    .ifTechnicalFailure().mapToSadPath(this::failureToSadPath);
```
where `Happy possibleHappyPath()`, `NewHappy happyMapping(Happy oldHappy)`, `BusinessFlow<Happy, Sad> possibleSadPath(Happy happy)` and `Sad failureToSadPath(Exception technicalFailure)` are local methods.

Then the recommended migration is to refactor like this:
```java
return HappyPath.happyPathAttempt(this::possibleSadPath)
    .ifTechnicalFailure().mapToSadPath(this::failureToSadPath);
```
where `possibleSadPath` is now a `BusinessFlow<Happy, Sad> possibleSadPath()` that calls `possibleHappyPath` and `happyMapping` internally.