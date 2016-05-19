# Proposal for the ACE Research Library

This proposal gives an overview of our current plans for the software project. Please feel free to request changes to it; none of it is set in stone yet.

## Project Summary

Academic research into animal welfare, especially high-quality, quantitative research, is still relatively scarce, but research from areas as diverse as economics, sociology, psychology, marketing, medicine, history, political science, and even computer science can at times inform policy and priorities setting to advance animal welfare.

The nonprofit organization Animal Charity Evaluators (ACE) is optimistic that the coming years will see an increase in high-quality targeted research into animal welfare, so now more than ever there is value in collecting, pruning, and organizing the research such that other researchers and implementing parties – companies, foundations, nonprofits, and government offices among them – can quickly gain an overview of it.

Just such a repository of annotated research is being maintained by the organization and is publicly accessible on its website. So far, however, it is but a list of links and abstracts organized into twelve broad categories. This form of organization is rapidly reaching its limits as the volume of research increases, the annotation detracts from the staff’s time, and the categorization aids readers less and less.

The goal of the ACE Research Library project is to provide ACE with an interface that aids the staff in entering new articles and papers and to provide the visitors of ACE’s website with powerful search and drilldown mechanisms. The software will be open source and agnostic of the user so that it can be used by anyone with similar requirements on their data organization.

## Status Quo of Annotation

Currently the annotation process is as follows:

1. every researcher informally notes interesting papers they come across,
2. periodically a researcher or intern aggregates these notes, including summaries and bibliographical information, and puts them into a spreadsheet, and
3. either the same person or someone from ACE’s communications team then transfers the new entries to the website.

The new ACE Research Library will greatly simplify the second step, make the third step obsolete, and, outside the scope of the annotation, provide a more powerful interface to the visitors.

## Project Scope

In detail, the software needs to provide:

- a user-friendly interface for the staff for entering research papers into a database that suggests meta data to the staff member based on some that was already entered,
- optionally, Neonion as an alternative input method,
- a programmable API, so the database is agnostic to the frontend that queries it,
- a sample frontend that allows access to the database from a website,
- a full-text search that can efficiently find words and phrases via an index of the linguistically analyzed body text of the research papers, and
- an automatic keyword or topic extraction that provides a more fine-grained alternative to the current categorization and, in ideal cases, automates the keyword annotation.

Naturally, the API and all code needs to be documented and unit-tested so that it can be maintained in the long term by the customer, possibly with the assistance of some of the team members. In addition, the project will be open source and hosted on a site such as Bitbucket where the community can contribute pull requests.

## Novelty / Existing Resources

In the early stages of the project we need to evaluate to what degree existing solutions can be integrated into the project. Two ways come to mind in which a third-party cloud-based reference manager could be useful:

1. it may provide a user-friendly interface for the customer to enter new research into the database, and
2. it may provide search and keyword extraction on a level that is sufficient for the customer.

If such a software has an API through which our software can access its database, then we could integrate it with the project, but it will be important to make trade-offs: Integrating it may be as work-intensive as creating and integrating a simpler component built by us within the same framework, and we also incur an external dependency – we need to be sure that the service will continue to be available and will not raise in price. Moreover, if it provides some functionality but not all functionality our customer needs, we may have to create our own backend anyway, and our customer would have to touch both for every entry, which surely would not be advisable.

Possible advantages may be:

1. access to metadata curated by other users,
2. autosuggestion of metadata based on URL, DOI, or ISBN,
3. automatic extraction of metadata and content from documents or web pages, and
4. full-text search across the curated literature list.

A shallow review of the technologies listed in the Wikipedia article “[Comparison of reference management software](https://en.wikipedia.org/wiki/Comparison_of_reference_management_software)” suggests a few solutions to test out. Some examples:

- Aigaion: Self-hosted, probably unmaintained
- BibBase: No data entry or search, either no API or undocumented
- BibSonomy: API, curated data, limited search, no automatic extraction
- CiteULike: Limited API, search, curated data, no automatic extraction
- colwiz: No API, curated data, search, no automatic extraction
- Mendeley: API, curated data, no search, automatic extraction only for PDFs
- refbase: Self-hosted, different technology stack, search, no curated data, no automatic extraction
- Zotero: API, search, curated data, no automatic extraction

Especially BibSonomy, Mendeley, and Zotero deserve further investigation (if colwiz provided and API it would be very promising too). All three would provide the advantage of curated data, Mendeley provides automatic extraction from PDF documents but not web pages, and Zotero is the only solution that provides a suitable search. There seems to be only one related app for Django, [django-tailordev-biblio](https://pypi.python.org/pypi/django-tailordev-biblio), and it does not seem to provide the features that would be interesting to our customer.

Integrating autosuggestion via an API such as that of EasyBib is probably not hard, so our prior is that the advantages of using any of these services will not outweigh the problems mentioned above, but we will review this assessment as a group as part of the project.

On this basis the rest of the proposal in its current state will assume that we use none of these third-party products in our project, but we may choose to revise this decision as we discover new evidence.

## Project Team

### Members

The team is being assembled. So far it consists of five people, who have signed up tentatively:

Name                 | Degree Course                 | Roles        | Comment
-------------------- | ---------------------------------- | ------------ | -------
Dominik Bechinie     | Master of math and CS         | Flexible     |
Denis Drescher       | Master of CS                  | Software architect, customer contact | Six years of professional experience in full stack development in Python
Maximilian Göhner    | Master of biology and CS      | Team manager | Experience with backend development in Python
Benjamin Kahl        | Bachelor of CS                | Flexible     | General Python experience
Taras Kolba          | Bachelor of CS                | Flexible     | Experience in Django and AngularJS development
Justus Pfannschmidt  | Bachelor of philosophy and CS | Flexible     | General Python experience
Pierre‑Antoine Rault |                               | Flexible     | Experience in backend development

More members are to be recruited via the Spline and computer science mailing lists of the university.

### Roles

One person in the team will be reserved for managerial tasks, including the specification of stories, scheduling of meetings with the customer and the assessors, communication with customer and assessors, and, if necessary, moderation of team discussions.

Apart from the role of the team manager, the specialization of the developers within the project will deliberately be left fluid. Through Kanban, team members can select the tasks they would like to work on. The efficiency that comes with experience is here a good reason for a developer to stick to areas of the development that they are versed in, but experimentation and the gained value of information are a good reason for the same developer to engage in areas that are novel to them. We want to leave all members the option to engage in both.

### Meetings

The team will meet every week at a set time as well as according to appointments with the assessors.

## Milestones

The start of the project is planned for the start of the semester, and the project is expected to take fourteen weeks to completion. These weeks are grouped into five milestones consisting of one to three iterations. In each iteration, a new feature of the deliverable will pass our internal QA and will then be presented to the customer for assessment. If either of these steps turns up flaws in implementation or specification, the feature will be revised accordingly.

Preliminary discussions with the customer have yielded a draft specification that can be grouped into milestones as follows. These can change if our communication with the customer reveals misunderstandings in the requirement analysis or if the customer’s needs change.

1. Milestone (2 weeks, 2016-04-21 to 2016-05-05):
    1. internal organization,
    2. technology decisions,
    3. preliminary interface design, so search frontend and admin interface development are decoupled,
    4. development of a first runnable version,
    5. deployment to a staging server, so the customer can observe our progress.
2. Milestone (3 weeks, to 2016-05-26): 
    1. seach frontend development using mock data,
    2. database models for the admin interface,
    3. API development on the controller layer,
    4. merging of development stands by updating the interfaces.
3. Milestone (3 weeks, to 2016-06-16):
    1. comparative research into search indices,
    2. comparative research into keyword extraction,
    3. continual indexation of primary storage,
    4. enrichment with keyword data,
    5. design of administrative interface.
4. Milestone (3 weeks, to 2016-07-07):
    1. polishing of search frontend with real data,
    2. polishing of administrative interface,
    2. improvement of keyword extraction by comparison to manual extractions,
    3. improvement of search in response to internal QA,
    4. integration of a clickstream analysis tool.
5. Milestone (3 weeks, to 2016-07-28):
    1. beta test with external users,
    2. analysis of clickstream data,
    3. correction of errors and inefficiencies,
    4. handoff to maintenance team if necessary.

Mid-term presentation: nA
Final presentation: probably 2016-07-29

Depending on the number of intermediate presentations we will be held to hold, the boundaries between the milestones may move by a few days. The ensuing milestone will need to be completed faster to make up for the delay. Such fluctuations should be expected.

## Methods of Software Engineering

For our internal organization we will pursue a lean approach by using Kanban as a basis and building on top of it if necessary (e.g., if we find that we have need for sprints). The team member that has assumed responsibility of the organization will maintain the structure of our Kanban board and create stories that the developers can pull and complete. The pull methodology is an important part of the Kanban workflow.

We enjoy test-driven development (TDD) but are aware that it requires strong specification. In many cases completion of the stories will require some measure of prototyping before the specification can even be codified. In such cases we will not enforce TDD lest the tests need to be rewritten with every change to the specification draft.

As a technical basis for the Kanban, we will experiment with the issue tracker of Bitbucket and fall back on Trello if the first should not suffice. Since we will use a Git repository hosted with Bitbucket for version control, the Bitbucket issue tracker may have some advantages over Trello.

The customer will of course inform our requirement analysis as it is refined with every iteration, but they will also receive access to our coordination systems so that they can view our low-level specifications to spot possible misunderstandings we are unaware of.

The source code of the project will be open source and we will put some emphasis on making it easy for other Python developers to contribute to the project in the long term.

## Advanced Technologies

### Generic Technologies

Broadly, the project will consist of a **Python** web framework such as **Django** to provide all the tools that will enable us to maintain a modular **MVC architecture**. The separation of concerns that comes with the orthogonality of the modules will be essential for us to work independently and minimize our communication overhead.

The programmable API will be **RESTful** and will build upon the **JSON standard**, which is light in syntax and easy to use from a JavaScript frontend.

As mentioned above, we will use **Git** for version control and Bitbucket for hosting and issue tracking.

**Buildout** is a useful tool for keeping builds of the software – and thus, significantly, also deployments – predictable. It is also easy to integrate with Django.

The **Gunicorn** webserver works well with Django and provides high performance. While we will use an **Nginx** server as reverse proxy in front of Gunicorn for static file serving and possibly caching, Gunicorn will do the heavy lifting of serving the dynamic content.

**PostgreSQL** will serve as our primary storage. It may be possible to integrate some indexation technologies tighly with PostgreSQL, but investigation and comparison of our options in this space will be part of our work, as detailed in the next subsection.

### Specialized Technologies

Some core features of the research library will require solutions from specialized fields of computer science. One of them is the planned **automatic keyword extraction**.

We have some superficial experience in the field of automatic summarization and in some general approaches and technologies in the space of **computational linguistics**, but comparing, employing, and tuning algorithms for keyword extraction will require much research and experimentation. If several approaches are feasible and similarly promising, we may even implement them in parallel to evaluate their respective performance over the course of the remaining weeks of development or even in A/B tests after the launch.

Another cluster of specialized technologies are those necessary for the **search**. The text from the academic publications will need to be analyzed – that is **tokenized and stemmed**, possibly with **boosting** and a separate analysis of **edge n-grams for typeahead autosuggestion** – in order to enable an advanced and user-friendly search over the documents.

Once that is achieved, it needs to be indexed. Our team has some experience with the popular technology **Elasticsearch**, and because an Elasticsearch server is already part of the Neonion project, it is probably easy to use that one. Alternatives are **Whoosh** and **PostgreSQL full text search**. The Python-based solutions would have the advantage over the Java-based Elasticsearch that it would be easier for the same developers that maintain our software to also maintain our search technology.

## Customer Contact

The customer, Animal Charity Evaluators, is a nonprofit organization that is still highly money and talent constraint. Hence it will be valuable for us to divert as little of the staff‘s time as possible. Accordingly we will decide on the means of communication with them depending on the issue at hand, the options being email and VoIP calls since they are based abroad.

The goal of our first milestone is to set up a staging server with a basic proof of concept running on it. Henceforth, we will continually deploy our latest development versions on this server where the customer can evaluate our progress and intervene in case of miscommunication.

In our experience, the first discussions will be most crucial to establishing a shared understanding of our expectations for the project. As a result the need for extensive calls will probably decrease over time. Nonetheless we will maintain a regular schedule for customer feedback – with each iteration – to avoid the unknown unknowns of miscommunication.

## Risk Management

As mentioned above, regular communication with the customer, be it verbally or by them reviewing our progress, will be crucial in alleviating possible risks of miscommunication.

If, against our current knowledge, extensive data cleaning may become necessary, we may face delays that can keep us from reaching our milestones in time. We expect this risk to be negligible as the data are manually annotated by the customer.

Similarly, we expect some degree of research analysis with the goal of extracting key elements from academic publication that will allow us to evaluate the performance of our algorithms. If, however, this research analysis should turn out to require more time than expected to yield sufficient data, delays may again ensue. Here the solution will be decrease our quality standards to keep the schedule and leave it to the maintainers to perform further tuning.

By far the greatest risk is that a team member finds that they signed up for too many courses or has some other reason not to perform up to par. This results in bottlenecks that retard our progress directly and can even become blockers when key parts of components remain unfinished and thus keep the whole team from progressing on the structure that depends on the component.

The problem can be mitigated but delays are likely if it should manifest itself. The mitigation strategy is the following:

The worst case is that the respective person either thinks that they can still catch up or pretends to think so, because then there is no hard cut off at which another person can take over their work and avoid the blocker scenario.

Hence such hard cut offs need to be introduced and enforced. Our weekly meetings provide a space for us to share our progress, so all stories need to be specified such that they can be completed between meetings. If a team member fails to do so and cannot provide a commensurate explanation, the story will be opened for reassignment. It is unavoidable that this procedure will incur some delay, but it is minimal compared to the blocker scenario.

## Grading

One method of grading of software projects that we have had positive experiences with is that of a personalizable aggregate grade. Primarily the project as a whole is evaluated, but dependent on the individual contributions of team members, increases and decreases of this collective grade are possible if necessary.

To facilitate the individual grading, one or two (as desired) presentations of the project, our progress, and our individual contributions will shed light on our individual as well as group performance.
