# Idea Brief — Family Tree

## Metadata

| Field | Value |
| --- | --- |
| Status | Draft for creator review. The creator has not approved the complete brief. |
| Session / source reference | Family-tree ideation conversation, creator replies R1–R5. Round 6 contained unanswered questions. |
| Owner | Project creator and product owner |
| Committed domain | Family heritage and connection across generations |
| Next consumer | Product definition, after creator confirmation |

## One-sentence product concept

A shared web application helps younger generations explore their family heritage and reconnect with relatives by finding their surname tree, adding family members and following relationships across generations.

## Product intent

| Dimension | Resolved answer and decision number | Creator rationale | Immediate consequence |
| --- | --- | --- | --- |
| Target user | Younger members of geographically dispersed families (D002) | Families have moved away from one another for work. | The tree must be understandable to people unfamiliar with earlier generations. |
| Job to be done / problem | Discover relatives across generations and find how to reach them (D003–D004). | Nuclear households and migration have scattered extended families. | Family links and contact visibility both affect usefulness. |
| Product promise | Bring family heritage and contact information together in one place (D001–D004, D029). | Help families stay connected. | A relative can be discoverable even if contact details are hidden. |
| Core loop | Sign in, find or create the surname tree, start at your node, expand a parent and add or correct relatives (D009–D010, D015, D021–D024, D028, D035, D038). | Shared corrections help build the whole tree. | Each contribution can extend what others discover. |
| V1 boundary | Collaborative tree, personal profiles, photos, visibility controls and parent, child and sibling actions (D024, D029–D030, D038). Notifications deferred (D031). | Keep the initial release simple (D008). | Event creation and spouse entry still need a release decision. |
| Success signal | Open. The creator has not specified observable V1 success. | D005 describes a later goal of including everyone in special occasions. | That goal cannot establish success for a release without notifications. |

## Domain language and behaviour edges

| Term or situation | Creator-confirmed meaning or behaviour | Boundary or exception | Decision number |
| --- | --- | --- | --- |
| Surname tree | One shared tree can contain disconnected branches. | Matching surnames alone establish no parent link. | D013–D014 |
| Account and person | A registered user has a person profile. Other relatives can exist without accounts. | Name and parents help identify a record. No ownership claim follows. | D022–D023, D035 |
| Branch connection | Connect through a common ancestor or a direct sibling relationship. | Shared-parent selection remains open. | D026–D027, D038 |
| Ancestor expansion | Start with the user and parents. Select either parent to reveal known ancestors. | Missing ancestors may be added. | D015, D028, D038 |
| Hidden information | Phone and address may be hidden. | Access through editing is unresolved. | D024, D029 |
| Connected person | A user may delete a person who has relatives. | No rule yet for surviving links. | D036 |

## Decision states

### Decided

| Confirmed choice | Decision number |
| --- | --- |
| Authenticated surname discovery and independent branches | D006–D010, D013–D014, D020–D021 |
| Personal starting node, name search, collaborative editing and no claiming | D015–D016, D022–D024, D035 |
| Relationship actions and progressive navigation | D026–D028, D038 |
| Contact visibility, photos and connected-person deletion | D029–D030, D036 |
| Backend first, React JS, Node.js and Firebase document storage grouped by surname. Free-tier hosting preferred. | D011–D012, D032–D033, D039–D040 |

### Open now

| Question | Why it matters now | Unconfirmed options, if any |
| --- | --- | --- |
| What would show that V1 helps younger relatives discover their heritage? | Establishes the release goal. | No criterion selected. |
| Which contact fields are required, and for whom? | Ancestors may have no available contact information. | Agent suggestion — unconfirmed. Require contact only for registered users. |
| Who can read, change or reveal hidden details through editing? | Shared editing and self-selection leave control unresolved. | Agent suggestion — unconfirmed. Restrict hidden fields to the contributor. |
| What survives deletion of a connected person, including a user’s starting node? | Deletion can break ancestry and navigation. | Agent suggestion — unconfirmed. Preserve links through an unnamed placeholder. |
| How should adding a sibling affect known parent links? | Siblings may share only one parent. | Agent suggestion — unconfirmed. Select shared parents explicitly. |
| Are spouse entry and event creation included in V1? | Earlier intent and the latest action list cover different scopes. | No release decision recorded. |

### Not yet specifiable / log

| Unresolved question | Missing information | Impact | When to revisit |
| --- | --- | --- | --- |
| How should notification recipients be determined? | Event scope and branch membership rules | Coverage across disconnected branches | Before notifications enter scope |
| How will storage and API operations enforce the rules? | Contact visibility, removal and relationship decisions | Data integrity and access | Backend design after product definition |
| Where will pictures be stored? | Storage configuration and hosting constraints | Cost and access | Architecture review |

### Out of scope

| Exclusion | Scope and duration | Creator decision number or stage boundary |
| --- | --- | --- |
| Profile claiming and claim verification | Removed from the current concept | D023 |
| Approval to add people and mandatory duplicate prevention | MVP | D008, D016 |
| Linking surname trees through marriage | Current relationship model | D018 |
| Notification delivery | Deferred beyond V1 | D031 |
| PRD, architecture and implementation | Later work | Ideation boundary |

## Decision log

R1 covers audience and purpose, R2 signup and technology, R3 tree identity,
R4 account and relationship behaviour, and R5 fields and permissions.
Source references identify creator replies by topic. A dash means the creator
gave no separate rationale. D039 and D040 capture earlier statements omitted
from the original numbered log.

| Sequence number | Creator decision | Creator rationale | Immediate consequence | Source reference | Status |
| --- | --- | --- | --- | --- | --- |
| D001 | Web application | — | Families access the tree through the web. | R1 web application | Current |
| D002 | Younger generations are the primary audience | Migration has scattered extended families. | Readers may be discovering their heritage for the first time. | R1 younger generation | Current |
| D003 | Show generations together | Families live apart. | Users can explore ancestry across generations. | R1 entire generations | Current |
| D004 | Include contacts and current addresses | Relatives move for work. | Visibility affects how relatives can reconnect. | R1 contact details and address | Current |
| D005 | Create events and notify the entire tree | Avoid missing anyone on special occasions. | Recipient scope matters across branches. | R1 special occasions | Notifications deferred by D031. Event timing open |
| D006 | Discover trees by surname | Surnames distinguish families in the creator’s Telugu context. | Surname is the search key. | R2 Telugu surnames | Current |
| D007 | Build trees from branches | Branches together form a family tree. | Contributors can grow parts independently. | R2 attach branches | Current |
| D008 | Allow adding people without approval | Keep the MVP quick. | Adding a relative needs no review. | R2 no restrictions to add | Current |
| D009 | Require authentication | — | Entry requires sign-in. | R2 authenticated | Current |
| D010 | Search before creating a tree | — | Check for an existing surname first. | R2 signup search | Current |
| D011 | Use React JS, Node.js and Firebase | — | Constrains later technology choices. | R2 technology stack | Current |
| D012 | Prefer free-tier hosting | — | Evaluate costs later. | R2 mostly free tier | Preference |
| D013 | One tree per surname | — | Matching surnames share a tree. | R3 surname uniqueness | Current |
| D014 | Allow independent branches | — | A shared tree need not imply known kinship. | R3 option 1-D | Current |
| D015 | Focus on the signed-in person | — | Navigation starts from a personal node. | R3 default node | Current |
| D016 | Allow duplicates for now | — | A search can find multiple entries for one person. | R3 no restrictions | Current |
| D017 | Let contributors choose visibility | — | Entry includes a visibility choice. | R3 make available to others | Clarified by D029 |
| D018 | Show a spouse without linking the birth family | — | Marriage does not join surname trees. | R3 option 2-A | V1 timing open after D038 |
| D019 | Claim by verified contact | — | Would require verification. | R3 option 3-B | Superseded by D023 |
| D020 | Store surname and user ID at signup | — | Account carries surname context. | R4 user object | Current |
| D021 | Create a missing tree and associate it with the user | — | The first registrant starts that tree. | R4 no family tree | Current |
| D022 | Allow unregistered people and give each user a person profile | — | Relatives can appear without signing up. | R4 person identity answers | Current |
| D023 | Remove profile claiming | Anyone can correct the shared tree. | A selected node does not prove identity. | R4 no claim functionality | Current |
| D024 | Allow signed-in users to add, update and delete across the app | Anyone should be able to correct errors. | Other contributors can alter records. | R4 authorization and corrections | Current |
| D025 | Start with father and mother only | — | Initial focus was ancestry. | R4 mother and father | Expanded by D038 |
| D026 | Derive extended relationships from fundamental links | — | Known connections support kinship discovery. | R4 option 2-B | Current |
| D027 | Allow common ancestors and direct sibling links | — | Branches can connect even with unknown parents. | R4 option 3-C | Exact sibling behaviour open |
| D028 | Expand ancestors from each parent | — | More generations appear on demand. | R4 click father or mother | Current |
| D029 | Allow hiding phone and address | — | Visibility must be distinguished from editing. | R4 show or hide | Current |
| D030 | Support stored profile pictures | — | Profiles can include images. | R4 profile picture | Current |
| D031 | Defer notifications | — | Initial use cannot rely on alerts. | R4 implement later | Deferred |
| D032 | Use a Firebase document database | — | Document storage is the chosen direction. | R5 document database | Current |
| D033 | Separate collections by surname | — | Group records by surname. | R5 different collection | Technical direction |
| D034 | Require surname, name and contact information | — | Missing contact details may block ancestor entry. | R5 mandatory fields | Exceptions open |
| D035 | Search by name and show both parents’ names | Help people identify a matching record. | Users can distinguish similar names when parents are known. | R5 search functionality | Current |
| D036 | Allow deleting connected people | — | Surviving links need a rule. | R5 deletion allowed | Aftermath open |
| D037 | Use male and female for now | — | Two gender options in the MVP. | R5 differentiate | Current |
| D038 | Allow adding parents, children and siblings | — | Tree growth extends beyond ancestors. | R5 relationship actions | Current |
| D039 | Work on the backend first | — | Prioritize unresolved data and relationship rules. | Resume request, backend first | Current |
| D040 | Serve the frontend at / and direct data requests through /api | — | Detailed routing remains open. | R4 default route and API | Technical direction |

## Handoff to product definition

| Handoff item | Summary and references |
| --- | --- |
| Decided | Use the personal node, surname tree and collaborative family connections as the core experience. See D013–D015, D023–D024, D028 and D038. |
| Open questions and blockers | Resolve the V1 success signal, contact requirements, private editing, deletion effects, sibling behaviour and release boundaries above. |
| Deferred items, why they can wait, and when to revisit | Alerts are outside V1. Revisit coverage before adding them. Technical contracts and picture storage can wait until product behaviour is agreed. |
| Out of scope | Keep claiming, approval workflows, enforced deduplication and cross-tree marriage links outside the current scope. |
| Readiness for product definition | Provisional. Resolve material blockers and review the revised brief with the creator before PRD development. |
| Creator confirmation and source reference | Pending. No approval of this complete brief has been recorded. |
