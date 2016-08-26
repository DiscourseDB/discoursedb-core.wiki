# High level entities

We need to have a clear mapping between the high-level entities in DiscourseDB (Discourses, DataSets, mysql databases) and the concepts that DataShop uses (Projects, Datasets) to expose DiscourseDB data:

<dl>
<dt>Project</dt>
<dd>Projects are the highest level in DataShop's hierarchy, and are the unit of granularity
at which DataShop users can be granted permission to view data.  Proposal: add a project table
to DiscourseDB.  A Project may have one or more (but typically just one) Discourse, and one or
more DataSets.  Project
would be a table in DiscourseDB, with high level data such as an id number, description, PI, 
IRB identifiers, etc.</dd>
<dt>Dataset</dt>
<dd>This is the smallest unit of data to which access can be controlled within DiscourseDB.  There can be multiple DataSets in a Project.  For example, a MOOC dataset might include a DataSet of all conversations exported from the MOOC itself, and another DataSet of tweets by the MOOC students. (Currently, DataSet is a string field in the DataSource table;
this would become its own table and the DataSources would refer to DataSet by an index.)</dd>
<dt>Project-Dataset table</dt>
<dd>This many-to-many index table will map Projects to DataSets, and the mapping will be governed by permissions we want to grant.  In the MOOC example above, suppose the MOOC-internal data requires a special agreement to access, but the Twitter data is public.  Then we might create one Project called "MOOC-ALL-PRIVATE" that points to both datasets, and "MOOC-TWITTER-ONLY" that points only to the twitter data.  The two Projects would be listed separately in DataShop, but DataShop's interface would access either project through the same REST endpoint.  The Twitter DataSet would only be stored once, but it would appear twice on the DataShop site.
<dt>Discourse</dt>
<dd>This would continue to be a theoretical grouping of related language use by a community, but would not be directly responsible for access permissions.  For convenience, though, there is a way in Spring to automatically generate a table mapping Discourses to Projects by tracing what Projects the Discourse's DiscourseParts belong to.  Most of the time, there will be a one-to-one tie between Discourse and Project; exceptions would be special projects granting limited access as described above, or situations where subsections of the data are broken into different Discourses for clarity.</dd>
<dt>SystemUser</dt>
<dd>This already exists -- a list of researcher users.  In the future it will contain whatever tokens and identifiers we need to associate these entries with Google OpenID or InCommon SAML records.
<dt>Annotations</dt>
<dd>Annotations have a field for which system user owns them.  For now, we propose to leave this blank (or call it ADMIN or something) for annotations that are properly part of the dataset, and label researchers' working annotations with their own SystemUser identifier.  By default researchers will see the ADMIN annotations and their own, but they'll be allowed to see each others' if they choose.  We'll implement that by putting a "see others' annotations" flag in service methods associated with Annotations.  In the future when we have a richer query interface, they should be able to search or filter on the names of other annotation owners.
</dl>
    
# User Authentication and Authorization

Spring Security provides a pretty general mechanism where we can swap out particular ways of identifying users, but expose them to DiscourseDB code in the same way (via a Java Bean object that knows the current user).  So we can start implementing researcher-specific behavior before it's decided how we will share identities with DataShop.

* Short term: we can use a dummy authentication method/honor system for workshops etc. where the user simply types in a name, and we use that to control visibility of Annotations as described above
* Medium term: We can add Google OpenID authentication, implement the Project and Dataset tables as described above, and add a Project identifier to all invocations of the REST API. This will let us serve up multiple unrelated projects on the same server without them being all intertwingled as they are now.
* Long term: We should then be prepared for integration with DataShop.  Still need to research if there are critical differences in how the flow of authentication happens between OpenID (Google) and SAML (InCommon), and how we will stay in sync with them about who has access to what.

# Security infrastructure

Spring Security has a facility called ACLs (Access Control List) that associates Principals (i.e. users or user groups) with object instances; it holds that information in a set of four tables, one of which would replace our SystemUsers table.  I think we could apply ACLs with "projects" being the principals, and container classes like DiscourseParts being the controlled-access objects, each object being linked to a list of projects that have access to it, and sub-objects like contributions, contexts, content having their permissions inferred from their container. 
* Advantage: ACL requires table rows for every object that it's applied to, for every principal allowed to use that object.  Using groups of users (projects) and just collections (DiscourseParts) could limit the explosion of those tables.
* Disadvantage: this implies an extra lookup from an object to its container, if you didn't get to the object through its container.  For example if we added full text search, we'd have to search the content table but the query would have to link in each Content item's Contribution, and each Contribution's DiscoursePart.  So there would be some overhead.

# Open questions

How will the Project and Dataset tables get filled in, and how will they be associated with users?  Will DataShop have a bureaucracy for managing permissions, and communicate somehow how to update our permissions database?

