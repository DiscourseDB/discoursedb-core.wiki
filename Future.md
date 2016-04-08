# Future Plans for DiscourseDB

## Entity-level security
DiscourseDB requires authentication methods for web access. When implementing this, it should be kept in mind that it would be very helpful to have a domain object level permission system in order to validate permissions on a per-object basis. One way of doing this would be with [Spring Security Domain ACLs](http://docs.spring.io/spring-security/site/docs/current/reference/htmlsingle/#domain-acls).