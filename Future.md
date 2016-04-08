# Future Plans for DiscourseDB

## Entity-level security
DiscourseDB requires authentication methods for web access. When implementing this, it should be kept in mind that it would be very helpful to have a domain object level permission system in order to validate permissions on a per-object basis. One way of doing this would be with [Spring Security Domain ACLs](http://docs.spring.io/spring-security/site/docs/current/reference/htmlsingle/#domain-acls).

## Multi-annotator support
Annotations are currently created without information about their creator. However, there are scenarios where it is necessary to differentiate between annotation based on their creators. In order to implement this, it has to be decided if we potentially want to keep track of multiple users associated with a single annotation. 
The easiest case would be to track a single creator for an annotation, but it wouldn't allow us to keep track of people who modify them.

## Annotation Type Systems
The annotation system in DiscourseDB is very flexible and makes no assumptions about the types of annotations that can be stored. In a practical environment, we most likely would like to know about the structure of the annotations employed in a particular instance of DiscourseDB. This could be achieved with an external type system which informs the user of available or possible annotations on a particular dataset and which can be used for integrity checks (are there annotations that are not defined in the schema? are all annotations valid?)