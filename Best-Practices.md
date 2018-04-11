# Best Practices
## Agile/Scrum
Our team uses a textbook Scrum method for prioritizing, estimating, and completing work.  This method provides a good amount of protection so that developers get long blocks of uninterupted time to do their work, but is still flexible enough to respond to the changing priorities of our leadership and sales teams.

Our backlog is made up of prioritized User Stories.  A User Story is the smallest amount of work that has value to the customer/user.  Our goal is to take all the work necessary for the creation and maintenance of our product and break it down to chunks of work that are manageable for the developers.

Our team has decided that our User Stories must have the following:

### User Story
The User Story should have a statement that lets the engineer know who wants the functionality, exactly what they want, and why they want it.

For example: As a WF portal user, I want to be able download offering information in PDF format so that I can share it with my customers in both electronic and paper form.

This lets us know who wants the functionality, what the functionality should be, and why they want it.  The work should be as small as possible, while still providing value to the user.  Obviously, the functionality described above could be broken down further, but this is the smallest amount of work that still provides value to the WF user.

### Acceptance Criteria
Every User Story must have an acceptance criteria (sometimes called a ‘definition of done’).  This is a statement that serves as a binary litmus test for whether a User Story is completed or not.  The Usert Story statement gives us purpose, but the acceptance criteria should provide unequivocal understanding of whether something is done or not.

Often times, the acceptance criteria may seem like a rehashing of the User Story.

Ex.: the user is able to download offering details in a PDF.

However, most user stories are no so clear cut.  For example, if we get feedback that “the login process is too ‘clicky’ and I can’t find what I need.”  We might generate User Stories with the following acceptance criteria:

Bad: Make the login process less clicky
Good: Users are able to log in with three clicks or fewer

Bad: Users can find their info quickly.
Good: From the landing page, users can access profile info, offering information, client info, or broker dealer info with a single click.

### Task
A user story may take more than one engineer to complete.  It is governed by value to the user/customer.  That is to say, it may be bigger than we like, but it is designed to capture business value.  A large User Story may require the work of three different engineers because it touches on three or more skillsets to deliver the value.

A task is different.  A task is owned by only one engineer.  A task is the smallest logical unit of work that advances our work toward completing a User Story.  A large User Story may have dozens of different tasks.

For example, for the following single User Story: As a WF portal sponsor, I want to be able to create an offering so that I can list new investment opportunities for others to see.

That statement captures a functionality that has value to our customers.  However, the tasks involved with completing this might looks like this:

Gather offering page use cases
Create offering page wireframe
Create offering page mockup
Define offering page fields
Map offering page fields to database fields
Create offering page
Verify offering page API functionality
Create integration tests
Create functionality tests
Document integrations

The task level is where developers spend most of their time.  It makes it easier to communicate problems and share work if we all have an understanding of how the engineers are completing their User Story.  It also provides a roadmap for each User Story.  This way if an engineer is out sick for a week, anyone following behind them can get an understanding of what the plan was for finishing the story and what work has already been accomplished.

### Wireframes/Mockups
We make a  customer facing product which means that we have to consider the appearance and flow of our product from the customer’s point of view.  For any User Story that is customer facing (and many that are not), we expect there to be a wireframe and mockup of how the functionality should look and perform.

A wireframe an image or set of images which displays the functional elements of a website or page, typically used for planning a site's structure and functionality.

A mockup is a model or replica of a machine or structure, used for instructional or experimental purposes.  For us, this is primarily used to show what a webpage should look like so that it’s easy to use and understand for our customer.

### Sprints/Timeboxes
At a high level, a project is governed by one of two things - time or quality.  For example when I tell my son to clean his room, I don’t really care how long it takes.  That project is governed by quality.  He’s not done until the room is clean (as defined by me).  Most projects are governed by time.  This is where the idea of the deadline comes from.  Of course we want quality, but the product is due by 3:00.  This is where we hear things like “Do the best you can,” implicit in this statement is the idea that you should do the best you can in the time you have.

At WealthForge, we expect our development work to be governed by quality.

Let’s say that again -

At WealthForge, we expect our development work to be governed by quality.

To help us create quality software while still respecting time constraints, we break our work down into time boxes (sprints).  These time boxes should protect the developer from random requests or frequent changes in priority/work.  At the start of the sprint, we figure out how much work we can take on over a two week period.  We accept work into our sprint, and after that we are mostly protected from additional work.  This gives us time (two weeks) to do quality work without interruption.  At the end of the two weeks, we review what we’ve done, and prepare for the next two weeks.


## Naming Conventions
Part of being on a team means doing work that is easily understood by your teammates.  It is incorrect to think that we are writing code for machines alone to understand.  All longstanding software will be read and re-read by multiple people, multiple times.  To make this easier for all the people who follow behind us, we have come up with some basic best practices for naming 

## Professionalism
Everything written will be professional.  This means emails, chat, code commits - Everything.  We have fun at the office.  We goof off and joke around.  We will be candid with criticism and concerns.  But we have to assume that there are forces at work out there that are looking for anything disparaging to say about WealthForge or its people.  The only way to counter these malevolent forces is to stay professional in all written communications.  Right Andrew?
