## Check Enum Availability
MY ENUM CHECK

 ```groovy
          def assessmentType = AssessmentType.getEnumConstants().find { it.key.toLowerCase() == securityParamMap.get('assessmentType').toLowerCase() }

```

## Enum Example
```groovy
enum NotificationType {

    ASSESSMENT_ORDER_EMAIL_NOTIFICATION("ASSESSMENT_ORDER_EMAIL_NOTIFICATION"),
    P2P_ORDER_EMAIL_NOTIFICATION_SCHEDULED("P2P_ORDER_EMAIL_NOTIFICATION_SCHEDULED"),

    final String value

    NotificationType(String value) {
        this.value = value
    }

    String toString() {
        value
    }
    String getKey() {
        name()
    }

    static def notificationTypesForP2P = EnumSet.of(ASSESSMENT_ORDER_EMAIL_NOTIFICATION, P2P_ORDER_EMAIL_NOTIFICATION_SCHEDULED)

}
```