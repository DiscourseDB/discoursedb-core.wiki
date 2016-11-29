TODO: this page will contain a generic overview of the necessary steps for creating a data converter

## Preparatory Steps: Create and configure new Maven Module
* Check out github.com/discoursedb/discoursedb-core into Eclipse as a Maven project
* Right click the discoursedb-core project in Eclipse package explorer, click New Project, and choose Maven Module
* Add this dependency to the project's pom.xml:

```xml
    <dependency>
        <groupId>edu.cmu.cs.lti</groupId>
        <artifactId>discoursedb-model</artifactId>
    </dependency>
```

## Basic structure of a converter

The following files are needed; use equivalent files in other converters as a guide:
* edu.cmu.cs.lti.discoursedb.io.<importer name> package containing a package-info.java file.  
* <importer>Converter.java, <importer>ConverterApplication.java, <importer>ConverterService.java

The ConverterApplication class just fires up Spring and collects command-line arguments

The Converter class organizes the large scale task of reading in data and calling ConverterService with
that data to put into the DiscourseDB database.

ConverterService and Converter need to be separate because the service is marked as @Transactional.  Everything in it happens in a single database transaction.  So the boundary between these two classes helps you divide up separate, atomic changes to the database. The converter will get bogged down if a "service" method tries to do everything; but if everything is done in the Converter class, an error could leave it out of sync.

(I might be wrong about the details of this tradeoff -- this is how I understand the way Oliver set up this pattern though).

## Implementation details

## A step-by-step Example (might be outdated)
Assume we want to represent the interactions in a simple discussion forum that is part of an online course. This discussion forum consists of a number of tree-like discussion threads. There are no other sub-spaces such as sub-forums. We assume that the forum posts cannot be edited once they have been posted.

The forum represents a distinct discussion space within the realm of the online course. Therefore, the online course is represented as an DiscourseDB _Discourse_ entity while the forum itself constitutes a _DiscoursePart_. Other discussion spaces, such as a chat would constitute separate DiscourseParts within the same Discourse.<br/>
**STEP 1:** ```DiscourseService#createOrGetDiscourse(String name)``` creates a new Discourse entity or retrieves an existing one with the same name. In case another dataset from the same course have already been imported before, the same Discourse entity should be used.

Since the forum is not organized in several subforums, we only require a single DiscoursePart. Otherwise, we could have represented each subforum as a DiscoursePart which are all related to a parent DiscoursePart with _DiscoursePartRelations_. This way, we can aggregate multiple sub-spaces to a single discussion space within the discourse.<br/>
**STEP 2**: ```DiscoursePartService#createOrGetTypedDiscoursePart(Discourse discourse, DiscoursePartTypes type)``` creates a DiscoursePart, relates it to the provided DiscoursePartType (here: FORUM) and links it to the provided discourse.

Once Discourse and DiscoursePart(s) are created, we can import the forum posts. Each Post translates to a DiscourseDB _Contribution_ which contains the meta information about the post such as creation date and number of up/downvotes or likes. The content of the post, i.e. the text, is not directly stored in the Contribution entity, but in a _Content_ entity. The Contribution related to a Content by means of the _current revision_ and _first revision_ relation. In our case, both relations would point to the same Content entity since we are not keeping track of textual edits. If changes in the texts are supposed to be tracked, multiple content entities would a linked list to represent the revision history and the two pointers in the associated Contribution point to the head and the tail of that list. The Contribution needs to have a ContributionType that representes its role in the discourse. In our case, we assign the type THREAD_STARTER for thread starter posts and POST for all other posts.<br/>
**STEP 3**: ```ContributionService#createTypedContribution(ContributionTypes type)``` creates a new Contribution with the given type (```ContributionTypes.THREAD_STARTER``` or ```ContributionTypes.POST```). ```ContentService#createContent()``` creates a new Content entity. Fill in the Contribution and Content details using the corresponding setters and then attached the content entity as first and last revision of the contribution using ```contribution.setFirstRevision(content)``` and ```contribution.setLastRevision(content)```

For many reasons, we might want to keep track of where the data for the newly created contribution came from. For this reason, we can link back to the data source and identify where in the data source the data can be found. This is done with a DataSourceInstance entity that can be associated with all _entities with source information_ (see [below](https://github.com/DiscourseDB/discoursedb-model#entity-classes-the-discoursedb-core-model))<br/>
**STEP 4:**: A DataSource can be added to a contribution entity like this: 		```dataSourceService.addSource(CONTRIBUTION_ENTITY, new DataSourceInstance(SOURCE_ID,SOURCE_ID_DESCRIPTOR,SOURCE_TYPE, DATA_SET_NAME))``` with <i>CONTRIBUTION_ENTITY</i> referring to the contribution object, <i>SOURCE_ID</i> defining the id of the cotribution in the dataset, SOURCE_ID_DESCRIPTOR defining where this id could be found (e.g. field name of the id), <i>SOURCE_TYPE</i>(optional) defining the type of data source (e.g. DataSourceTypes.EDX) and <i>DATA_SET_NAME</i> defining the dataset that is being imported (e.g. filename, database version, etc). Adding a data source to the content works similarly.
	
The User entity associated with the Content indicates the author of the Contribution. <br/>
**STEP 5:**: A User can be created and linked to a content entity like this: 	```UserService#createOrGetUser(Discourse discourse, String username)```. In most cases, you want to keep track of the source of the user. To automatically associate a user with a DataSourceIntance upon creation, user ```UserService#createOrGetUser(Discourse discourse, String username, String sourceId, String sourceIdDescriptor, DataSourceTypes dataSourceType, String dataSetName)```. The additional fields correspond to the fields in the DataSourceInstance description above. Once the user is created, ```content.setAuthor(user)``` establishes a relations between the user and the content they created.

At this point, the contributions and the immediately related entities are fully set up. As a final stept the contribution needs to be associated with the DiscoursePart we set up in the beginning.<br/>
**STEP 6:**: A contribution can be associated with a DiscoursePart using ```DiscoursePartService#addContributionToDiscoursePart(Contribution contrib, DiscoursePart part)```

At this point all contributions, users etc are successfully imported, but we still need to establish relationships between contributions to represent the reply structure of the forum. This can be achieved by establishing _DiscoursRelation_ entities that connect pairs of Contribution entities. Since these entities need to reference existing Contribution entities, we need to assure that the Contributions are in the database before creating the relations. This can e.g. be done by adding relations in a second iteration after importing all contributions.<br/>
**STEP 7:**: A DiscourseRelation between two Contributions can be created using ```DiscourseRelationService#createDiscourseRelation(Contribution sourceContribution, Contribution targetContribution, DiscourseRelationTypes type)```. In our forum example, a Contribution _reply_ that replies to a Cotribution _parent_ would be linked with ```discourseRelationService.createDiscourseRelation(parent, reply, DiscourseRelationTypes,REPLY)```.
