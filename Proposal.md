# Proposal for Software Project

## Project Context

Academic research into animal welfare, especially high-quality, quantitative research, is still relaitvely scarce, but research from areas as diverse as economics, sociology, psychology, marketing, medicine, history, political science, and even computer science can at times inform policy and priorities setting to advance animal welfare.

The nonprofit organization Animal Charity Evaluators (ACE) is optimistic that the coming years will see an increase in high-quality targeted research into animal welfare, so now more than ever there is value in organizing the research such that other researchers and implementing parties – companies, foundations, nonprofits, and government offices among them – can efficiently gain an overview of it.

Just such a repository of annotated research is being maintained by the organization and is publically accessible on its website. So far, however, it is but a list of links and abstracts organized into twelve broad categories. This form of organization is rapidly reaching its limits as the volume of research increases and the categorization aids readers less and less.

## Project Scope

To remedy these limitations, a software is needed that provides:

- a user-friendly interface for entering research papers into a database,
- a programmable API, so the database is agnostic to the frontend that queries it,
- a sample frontend that allows access to the database from a website,
- a search that can efficiently find words and phrases via an index of the linguistically analyzed body text of the research papers,
- an automatic keyword or topic extraction that provides a more fine-grained alternative to the current categorization, and possibly
- an interface to one or several other databases of open access research.

Naturally, all code needs to be documented and unit-tested so that it can be maintained in the long term by the customer, possibly with the assistance of some of the team members.

## Project Team

The team is too be assembled. So far it consits of Denis Drescher, a master’s student of computer science with about six years of professional experience in full stack development in Python.

More members are to be recruited via the Spline and computer science mailing lists of the university.

One person in the team will be reserved for managerial tasks, including the specification of stories, scheduling of meetings with the customer and the assessors, communication with customer and assessors, and, if necessary, moderation of team discussions.

The team will meet every week at a set time.

## Milestones

The start of the project is planned for the start of the semester. The project is expected to take fourteen weeks to completion.

1. Internal organization and deployment of a first runnable proof of concept to a staging server. (2 weeks.)
2.

## Methods of Software Engineering

For our internal organization we will pursue a lean approach by using Kanban as a basis and building on top of it if necessary (e.g., if we find that we have need for sprints). The team member that has assumed responsibility of the organization will maintain the strucure of our Kanban board and create stories that the developers can pull and complete. The pull methodology is an important part of the Kanban workflow.

We enjoy test-driven development (TDD) but are aware that it requires strong specification. In many cases completion of the stories will require some measure of prototyping before the specification can even be codified. In such cases we will not enforce TDD lest the tests need to be rewritten with every change to the specification draft.

As a technical basis for the Kanban, we will experiment with the issue tracker of Bitbucket and fall back on Trello if the first should not suffice. Since we will use a Git repository hosted with Bitbucket for version control, the Bitbucket issue tracker may have some advantages over Trello.

The source code of the project will be open source and we will put some emphasis on making it easy for other Python developers to contribute to the project in the long term.
