We currently have ad-hoc "types" for entities in the database, that are different for each dataset that we import.
These could be unified into a simpler universal set of types, at the risk of losing some specificity for each dataset.
What follows is a proposed renaming from existing specific types to more universal generic types.  These could simply be changed, or maybe we could have *two* type fields for each entity: a generic and a specific type.

(to do: add table for each entity, including annotations and features; add proposed definition/criterion of each generic type)

| Entity | Generic type | Specific types |
| ------ | ------ | ---- |
| Contribution | THREAD_STARTER | THREAD_STARTER, NODE_ACTIVITY, TWEET |
|   | CONTEXT_ITEM | GOAL_NOTE, LEARNING_GOAL, COMPETENCE, TARGET_LEARNING_GOAL, TARGET_COMPETENCE, GIT_COMMIT_MESSAGE, BAZAAR_IMAGE, WIKI_PAGE |
|   | REPLY | POST, NODE_COMMENT, PIAZZA_FOLLOWUP, PIAZZA_STUDENT_ANSWER, GIT_COMMIT_COMMENT |
|   | PRIVATE_MESSAGE | PRIVATE_MESSAGE |
| | |
| DiscoursePart | WIKI | GITHUB_WIKI |
|  | CONTRIBUTION | PIAZZA_NOTE | 
|  | FORUM | THREAD, SUBFORUM, GITHUB_ISSUE, GITHUB_PUSH, PIAZZA_QUESTION, FORUM, GITHUB_REPO, GITHUB_OWNER_REPOS |
|  | CHATROOM | CHATROOM, TALK_PAGE, PROSOLO_SOCIAL_ACTIVITY |
|  | UNKNOWN | PROSOLO_COURSE_CREDENTIALS |
|  | BLOG | PROSOLO_BLOG |
| | |
| DiscoursePartRelation | SUBPART | SUBPART, TALK_PAGE_HAS_DISCUSSION |
| | |
| DiscoursePartInteractions | CREATE | CREATE, GIT_PUSH |
| | JOIN | JOIN, WATCH |
| | LEAVE | LEAVE, UNWATCH |
| | DELETE | DELETE |
| | REFER | REFER |
| | UNKNOWN | READY, UNREADY | 
| | FORK | FORK_FROM |
| | MERGE | GIT_PULL_REQUEST_MERGE |
| | CLOSE | GIT_ISSUE_CLOSE |
| | |



